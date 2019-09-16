*This markdown is for ELE3021 Hanyang University Operating Systems class.  
Our goal is to design make a light-weight process which is simplified version of pthread, and furthermore, make them to interact properly with the services already provided by the operating system.*

## **Idea**
-------------------------------------------------------------------
### First step : Basic LWP Operations - Create, Join and Exit
* There are 3 system calls to create and end threads, `thread_create()`, `thread_exit()`, `thread_join()` 
* Each process has a thread id called 'tid', and default is 1. Only thread checks tid, while process does not.
*  Also, for 'retval', each process stores its return value at 't_retval'.
* 'thread_create()' creates thread, and copies information of process except stack address. And allocates stack address of thread itself in same address space of parent process.
* 'thread_exit()' gets return value of thread, and passes it out.
* 'thread_join()' wait for the thread specified by the argument to terminate. This cleans up the resources allocated to the thread such as a page table, allocated memories and stacks. This gets the return value of thread through `thread_exit()`

### Second step : Interaction with system calls in xv6
* A newly created thread must interact properly with the services already provided by the operating system. Therefore, it is necessary to consider how to operate when calling other system calls in the multithreaded environment by threads that I made.
* The system calls to consider include `exit()`, `fork()`, `exec()`, `sbrk()`, `kill()`, `pipe()`, `sleep()`, etc.
* Also, threads should be scheduled properly by schedulers I made earlier, MLFQ and stride schedulers.


## **Structure**
---------------------------------------------------------------------
### int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg);

```cpp
int thread_create (thread_t* thread, void* (*start_routine)(void *), void* arg)
{
    int i;
    struct proc *p;
    //struct proc *th;
    //double tempcpu = 0;
    int ba; //base address
    //allocates threads which looks exactly same as process except kernal stack 
    p = allocproc();
    nextpid--;
    if(p == 0){
        cprintf("process allocation fail!\n");
        return -1;
    }
    
    //declares thread's parent as proc
    if(proc->threadflag == 0){
        p->parent = proc;
    }
    else
        p->parent = proc->parent;

    //'threadYN[i]' is for checking thread existence indexing by tid.
    //checking through threadYN, allocates empty tid.
    /*
    for(i=0; i<64; i++){
        if(proc->threadYN[i]==0){
            p->tid = i;
            proc->threadYN[i] = 1;
            break;
        }
    }*/

    //does not care about tid and stack sequence.
    //just allocates tid sequentially.
    p->tid = nexttid;
    nexttid++;
    
    //returns thread id
    *thread = p->tid;
    
    //copies information of parent process, and turns flag on.
    p->threadflag = 1;
    safestrcpy(p->name, proc->name, sizeof(proc->name));
    p->pid = proc->pid; 
    *p->tf = *proc->tf;
    p->sz = proc->sz;
    //p->tf->eax = 0;
    p->pgdir = proc->pgdir;
    p->mode = proc->mode;
    p->pass = 0;
    p->stride = 0;
    for(i=0;i<NOFILE;i++){
        if(proc->ofile[i])
            p->ofile[i] = filedup(proc->ofile[i]);
        p->cwd = idup(proc->cwd);
    }
    //allocates new stack address for thread.
    //should allocate 4KB, including arg & ret.
    ba = proc->sz + (uint)(2*PGSIZE*(p->tid));
    
    //allocates new memory size using allocuvm();
    p->sz = allocuvm(p->pgdir, ba, ba + PGSIZE*2);
    p->threadbase = ba;
    p->tf->esp = ba + 4092;
    *((uint*)(p->tf->esp)) = (uint)arg;
    p->tf->esp -= 4;
    *((uint*)(p->tf->esp)) = 0xFFFFFFFF;
    //changes eip to 'start_routine'
    p->tf->eip = (uint)start_routine;
    //cprintf("p->mode : %d, proc->mode : %d\n",p->mode,proc->mode); 
    
    /*    
    if(proc->mode == 1){
        proc->totalthread++;
        tempcpu = (double)(proc->cpushare)/(double)(proc->totalthread+1);
        proc->stride = (double)(1000/tempcpu);
        p->stride = (double)(1000/tempcpu);
        
        for(th = ptable.proc; th < &ptable.proc[NPROC]; th++){
            if(th->pid == proc->pid && th->mode == 1){
                th->stride = proc->stride;
                th->cpushare = tempcpu;
            }
        }  
    }
    */
    acquire(&ptable.lock);
    p->state = RUNNABLE;
    release(&ptable.lock);
    
    return 0;
}
```

* Allocates thread using `allocproc()`, and points to process as thread's parent.
* tid is allocated sequentially from 1.
* Rest variables in 'struct proc' will be copied from parent.
* Change eip to point 'start_routine', which is the function thread should execute.
* Then, allocates new stack address(4KB) for thread, at same address space of parent process. I made this function to allocate stack for proper size.
* Allocate new memory size of thread using `allocuvm()`, and store base address of each thread.
* esp register should check arg & ret.
* After all, change state to 'RUNNABLE' with locking.

### void thread_exit(void *retval);
```cpp
void 
thread_exit(void* retval)
{
    int fd;
    double tempcpu = 0;
    struct proc * p;
    // Close all open files.
    for(fd = 0; fd < NOFILE; fd++){
        if(proc->ofile[fd]){
            fileclose(proc->ofile[fd]);
            proc->ofile[fd] = 0;
        }
    }
    begin_op();
    iput(proc->cwd);
    end_op();
    proc->cwd = 0;
    acquire(&ptable.lock);
    //in addition to normal 'exit()',
    //thread_exit() needs to store 'retval'.
    proc->t_retval = retval;
    
    // Parent might be sleeping in wait().
    wakeup1(proc->parent);
    // Jump into the scheduler, never to return.
    proc->state = ZOMBIE;
    
    proc->parent->totalthread--;
    tempcpu = (double)cpu_share/(double)(proc->parent->totalthread+1);
    //proc->cpushare = tempcpu;
    proc->stride = (1000/tempcpu);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->pid == proc->pid && p->threadflag == 1){
            p->stride = proc->stride;
            p->cpushare = tempcpu;
        }
    }
    proc->mode = 0;
    sched();
    panic("zombie exit");
}
```
* This system call is almost same to `exit()` in xv6.
* In addition to 'exit()', this system call needs to store 'retval', with is return value of the thread.

### int thread_join(thread_t thread, void **retval);
```cpp
int
thread_join(thread_t thread, void** retval)
{
    struct proc* p;
    
    acquire(&ptable.lock);
    
    for(;;){
        for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
            if(p->tid != thread)
                continue;
            if((p->state == ZOMBIE) && (p->threadflag == 1)){
                //contains retval;
                *retval = p->t_retval; 
                
                kfree(p->kstack);
                p->kstack = 0;
                //deallocates memory size to past state using deallocuvm();
                deallocuvm(p->pgdir, p->threadbase + 2*PGSIZE, p->threadbase);
                
                p->threadflag = 0;
                p->name[0] = 0;
                p->killed = 0;
                p->parent = 0;
                p->tid = 0;
                p->pid = 0;
                p->state = UNUSED;
                nexttid = 1;
                release(&ptable.lock);
                //if thread_join() succeeds, returns 0;
                return 0;
            }
            if(proc->killed){
                release(&ptable.lock);
                return -1;
            }
            sleep(proc, &ptable.lock);
        }
    }
}
```
* Checks through ptable, and find thread whose state is 'ZOMBIE'.
* Then, change memory size using `deallocuvm()`, with base address stored at `thread_create()`.
* Finally, empty rest variables and return 0. If not, it goes to sleep();

## **Interaction with system calls**
-----------------------------------------------------------------------
### exit(), wait()
```cpp
void
exit(void)
{
    struct proc *p;
    int fd;
    if(proc == initproc)
        panic("init exiting");
    
    //cprintf("exit into\n");
    
    if(proc->threadflag == 1){
        for(fd = 0; fd < NOFILE; fd++){
            if(proc->parent->ofile[fd]){
                fileclose(proc->parent->ofile[fd]);
                proc->parent->ofile[fd] = 0;
            }
        }
        begin_op();
        iput(proc->parent->cwd);
        end_op();
        proc->parent->cwd = 0;
    }
    
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->pid == proc->pid && p->threadflag == 1){
            for(fd = 0; fd < NOFILE; fd++){
                if(p->ofile[fd]){
                    fileclose(p->ofile[fd]);
                    p->ofile[fd] = 0;
                }
            }
            begin_op();
            iput(p->cwd);
            end_op();
            p->cwd = 0; 
        }
    }
    // Close all open files.
    for(fd = 0; fd < NOFILE; fd++){
        if(proc->ofile[fd]){
            fileclose(proc->ofile[fd]);
            proc->ofile[fd] = 0;
        }
    }
    begin_op();
    iput(proc->cwd);
    end_op();
    proc->cwd = 0;
    acquire(&ptable.lock);
    
    if(proc->threadflag == 0)
        wakeup1(proc->parent);
    else
        wakeup1(proc->parent->parent);
    
    // if i am thread, make me orphan and
    // also change parent to zombie because
    // proc->parent->parent woke up.
    if(proc->threadflag == 1){
        proc->t_orphan = 1;
        proc->parent->state = ZOMBIE;
    }
    // terminate all abandoned children through ptable.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        // if caller is thread
        if(proc->threadflag == 1){
            // change other threads(brothers) to orphan
            if(p->threadflag == 1 && p->pid == proc->pid){
                p->t_orphan = 1;
                p->state = ZOMBIE;
            }
        }
        // if caller is process
        if(proc == p->parent){
            // when child is thread
            if(p->threadflag == 1){
                p->t_orphan = 1;
                p->state = ZOMBIE;
            }
            // when child is just process, pass abandoned children
            // to init.
            p->parent = initproc;
            if(p->state == ZOMBIE){
                wakeup1(initproc);
            }
        }
    } 
    //cprintf("went through for loop\n");
    
    // In stride scheduling, initialize total and pass
    // to prevent error when percentage exceeds 80%
    totalcpu -= proc->cpushare; 
    proc->cpushare = 0;
    proc->pass = 0;
    // Jump into the scheduler, never to return.
    proc->state = ZOMBIE;
    sched();
    panic("zombie exit");
}
```
```cpp
int
wait(void)
{
    struct proc *p;
    int havekids, pid;
 
    acquire(&ptable.lock);
    for(;;){
        // Scan through table looking for exited children.
        havekids = 0;
        
        for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
            if(p->t_orphan == 1 && p->threadflag == 1 && p->state == ZOMBIE){
                pid = p->pid;
                deallocuvm(p->pgdir, p->threadbase + 2*PGSIZE, p->threadbase);
                kfree(p->kstack);
                p->kstack = 0;
                p->pid = 0;
                p->threadflag = 0;
                p->parent = 0;
                p->name[0] = 0;
                p->killed = 0;
                p->state = UNUSED;
                p->t_orphan = 0;
            }
        }

        for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
            if(p->parent != proc)
                continue;
            havekids = 1;
           
            if(p->state == ZOMBIE && p->threadflag == 0){
                // Found one.
                pid = p->pid;
                kfree(p->kstack);
                p->kstack = 0;
                freevm(p->pgdir);
                p->pid = 0;
                p->parent = 0;
                p->name[0] = 0;
                p->killed = 0;
                p->state = UNUSED;
                release(&ptable.lock);
                return pid;
            }
        }
      
        // No point waiting if we don't have any children.
        if(!havekids || proc->killed){
            release(&ptable.lock);
            return -1;
        }
        
        // Wait for children to exit.  (See wakeup1 call in proc_exit.)
        sleep(proc, &ptable.lock);  //DOC: wait-sleep
    }
}
```
* `exit()` exits the current process.  Does not return.
* An exited process remains in the zombie state until its parent calls `wait()` to find out it exited.
* There can be lots of threads made by process which will be exited. Then, those threads will be orphan so you need to terminate all orphan threads.
* Also, if `exit()` is called in thread, you need to also terminate parent and wakeup parent's parent to operate `wait()`, and terminate all other threads who have same pid.
* In proc.h, I made a flag for orphan named `int t_orphan`.
* In `exit()`, with checking all threads explained above as orphans, I also need to close open files of those threads because no other functions will do that.
* In `wait()`, search through ptable for orphan threads and deallocate all those orphan threads. 

### fork()
```cpp
int
fork(void)
{
    int i, pid;
    struct proc *np;
    // Allocate process.
    if((np = allocproc()) == 0){
        return -1;
    }

    // Copy process state from p.
    if(proc->threadflag == 0){
        if((np->pgdir = copyuvm(proc->pgdir, proc->sz)) == 0){
            kfree(np->kstack);
            np->kstack = 0;
            np->state = UNUSED;
            return -1;
        }
    }
    else if(proc->threadflag == 1){
        if((np->pgdir = copyuvm2(proc->pgdir, proc->sz)) == 0){
            kfree(np->kstack);
            np->kstack = 0;
            np->state = UNUSED;
            //deallocuvm(np->pgdir, np->threadbase + 2*PGSIZE, np->threadbase);
            return -1;
        }
    }
    np->sz = proc->sz;
    np->parent = proc;
    *np->tf = *proc->tf;
    np->threadflag = 0;
    // Clear %eax so that fork returns 0 in the child.
    np->tf->eax = 0;
    for(i = 0; i < NOFILE; i++)
        if(proc->ofile[i])
            np->ofile[i] = filedup(proc->ofile[i]);
    np->cwd = idup(proc->cwd);
    safestrcpy(np->name, proc->name, sizeof(proc->name));
    pid = np->pid;
    acquire(&ptable.lock);
    np->state = RUNNABLE;
    release(&ptable.lock);
    return pid;
}
```
* `fork()` creates a new process copying p as the parent, and sets up stack to return as if from system call.
* Caller must set state of returned proc to 'RUNNABLE'.
* When proc is thread, panic is called at `copyuvm()` because of pointing same page directory. 
* So I made a new function `copyuvm2()` which ignores condition checking 'page not present' if proc is thread.

### exec()
```cpp
int
exec(char *path, char **argv)
{
  char *s, *last;
  int i, off;
  uint argc, sz, sp, ustack[3+MAXARG+1];
  struct elfhdr elf;
  struct inode *ip;
  struct proghdr ph;
  pde_t *pgdir, *oldpgdir;
  begin_op();
  if((ip = namei(path)) == 0){
    end_op();
    return -1;
  }
  ilock(ip);
  pgdir = 0;
  // Check ELF header
  if(readi(ip, (char*)&elf, 0, sizeof(elf)) != sizeof(elf))
    goto bad;
  if(elf.magic != ELF_MAGIC)
    goto bad;
  if((pgdir = setupkvm()) == 0)
    goto bad;
  // Load program into memory.
  sz = 0;
  for(i=0, off=elf.phoff; i<elf.phnum; i++, off+=sizeof(ph)){
    if(readi(ip, (char*)&ph, off, sizeof(ph)) != sizeof(ph))
      goto bad;
    if(ph.type != ELF_PROG_LOAD)
      continue;
    if(ph.memsz < ph.filesz)
      goto bad;
    if(ph.vaddr + ph.memsz < ph.vaddr)
      goto bad;
    if((sz = allocuvm(pgdir, sz, ph.vaddr + ph.memsz)) == 0)
      goto bad;
    if(ph.vaddr % PGSIZE != 0)
      goto bad;
    if(loaduvm(pgdir, (char*)ph.vaddr, ip, ph.off, ph.filesz) < 0)
      goto bad;
  }
  iunlockput(ip);
  end_op();
  ip = 0;
  // Allocate two pages at the next page boundary.
  // Make the first inaccessible.  Use the second as the user stack.
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(pgdir, sz, sz + 2*PGSIZE)) == 0)
    goto bad;
  clearpteu(pgdir, (char*)(sz - 2*PGSIZE));
  sp = sz;
  // Push argument strings, prepare rest of stack in ustack.
  for(argc = 0; argv[argc]; argc++) {
    if(argc >= MAXARG)
      goto bad;
    sp = (sp - (strlen(argv[argc]) + 1)) & ~3;
    if(copyout(pgdir, sp, argv[argc], strlen(argv[argc]) + 1) < 0)
      goto bad;
    ustack[3+argc] = sp;
  }
  ustack[3+argc] = 0;
  ustack[0] = 0xffffffff;  // fake return PC
  ustack[1] = argc;
  ustack[2] = sp - (argc+1)*4;  // argv pointer
  sp -= (3+argc+1) * 4;
  if(copyout(pgdir, sp, ustack, (3+argc+1)*4) < 0)
    goto bad;
  // Save program name for debugging.
  for(last=s=path; *s; s++)
    if(*s == '/')
      last = s+1;
  safestrcpy(proc->name, last, sizeof(proc->name));
  // Commit to the user image.
  oldpgdir = proc->pgdir;
  proc->pgdir = pgdir;
  proc->sz = sz;
  proc->tf->eip = elf.entry;  // main
  proc->tf->esp = sp;
  switchuvm(proc);
  // if proc is thread, you don't need to free oldpgdir.
  if(proc->threadflag == 0){
    freevm(oldpgdir);
  }
  return 0;
 bad:
  if(pgdir)
    freevm(pgdir);
  if(ip){
    iunlockput(ip);
    end_op();
  }
  return -1;
}
```
* `exec()` is a functionality of an operating system that runs an executable file in the context of an already existing process, replacing the previous executable.
* In exec, if proc is thread, you don't need to free oldpgdir.
* So I made `freevm(oldpgdir)` to be executed only if proc is not thread.

### sbrk()
```cpp
int
growproc(int n)
{
    uint sz;
    
    if(proc->threadflag == 1)
        sz = proc->parent->sz;
    else
        sz = proc->sz;

    if(n > 0){
        if((sz = allocuvm(proc->pgdir, sz, sz + n)) == 0)
            return -1;
    } else if(n < 0){
        if((sz = deallocuvm(proc->pgdir, sz, sz + n)) == 0)
            return -1;
    }

    if(proc->threadflag == 1){
        proc->parent->sz = sz;
    }
    else{
        proc->sz = sz;
    }

    switchuvm(proc);
    return 0;
}
```
* `sbrk()` calls dynamically change the amount of space allocated for the data segment of the calling process. The change is made by resetting the program break of the process, which determines the maximum space that can be allocated.
* Inside `sbrk()`, there is `growproc()`, which grows current process's memory by n bytes.
* In `growproc()`, if proc is thread, change 'sz' of 'proc->parent', not 'proc'.

### kill()
```cpp
    int
kill(int pid)
{
    struct proc *p;
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->pid == pid){
            p->killed = 1;
            // Wake process from sleep if necessary.
            if(p->state == SLEEPING)
                p->state = RUNNABLE;
            release(&ptable.lock);
            return 0;
        }
    }
    release(&ptable.lock);
    return -1;
}
```
* `kill()`  is a command used to send a signal to a process. By default, the message sent is the termination signal, which requests that the process exit.
* In xv6, `kill()` kills the process with the given pid. Process won't exit until it returns to user space.
* If more than one thread is killed, all threads must be terminated and the resources for each threads in that process must be cleaned up.

### pipe()
* All threads must share a pipe and when reading or writing and data should be synchronized and not be duplicated.
* In 'pipe.c', there is function `pipealloc()'.

### sleep()
```cpp
void
sleep(void *chan, struct spinlock *lk)
{
    if(proc == 0)
        panic("sleep");
    if(lk == 0)
        panic("sleep without lk");
    // Must acquire ptable.lock in order to
    // change p->state and then call sched.
    // Once we hold ptable.lock, we can be
    // guaranteed that we won't miss any wakeup
    // (wakeup runs with ptable.lock locked),
    // so it's okay to release lk.
    if(lk != &ptable.lock){  //DOC: sleeplock0
        acquire(&ptable.lock);  //DOC: sleeplock1
        release(lk);
    }
    // Go to sleep.
    proc->chan = chan;
    proc->state = SLEEPING;
    sched();
    // Tidy up.
    proc->chan = 0;
    // Reacquire original lock.
    if(lk != &ptable.lock){  //DOC: sleeplock2
        release(&ptable.lock);
        acquire(lk);
    }
}
```
* When a specific thread executes a sleep system call, only the requested thread should be in the sleeping state for the requested time. If a thread is terminated, sleeping thread also has to be terminated.

### stride scheduling
```cpp
int
set_cpu_share(int cpu_share)
{
   struct proc* p;
   proc->mode = 1;
   int totalthread2 = 0;
   double tempcpu = 0;
   for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
       if(p->pid == proc->pid && p->threadflag == 1){
           p->mode = 1;
           totalthread2++;
       }
   }
   if(totalcpu + cpu_share > 80){
       return -1;
   }
   totalcpu = totalcpu + (double)cpu_share;
   proc->cpushare = cpu_share;
   
   tempcpu = (double)cpu_share/(double)(totalthread2+1);
    
   proc->stride = (1000/tempcpu);
   for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
        if(p->pid == proc->pid && p->threadflag == 1 && p->mode == 1){
            p->stride = proc->stride;
            p->cpushare = tempcpu;
        }
   }
   return 0;
}
```
* Threads are scheduled by MLFQ scheduler like the normal process by default. 
* If a thread calls `set_cpu_share()` function, all threads belonging to the same process are scheduled by Stride scheduler and share the time slice for that process. 
* In stridetest1, when a process is already being scheduled by Stride scheduler, subsequent threads spawned in the process will share the time slice for the process.
* In stridetest2, threads are created first, and then calls `set_cpu_share()`. So I made `set_cpu_share()` to check every threads who has same pid with caller to share the time slice.

## **Result**
-----------------------------------------------------------------------
![os_2_1](https://user-images.githubusercontent.com/33930852/64948967-21d71480-d8b3-11e9-8104-823eef89e361.JPG)
![os_2_2](https://user-images.githubusercontent.com/33930852/64948968-21d71480-d8b3-11e9-90fb-eb65ce8ac9bb.JPG)
![os_2_3](https://user-images.githubusercontent.com/33930852/64948971-226fab00-d8b3-11e9-9bce-436351ff2fe6.JPG)
![os_2_4](https://user-images.githubusercontent.com/33930852/64948972-226fab00-d8b3-11e9-8e68-7ba6b5d8a2ae.JPG)