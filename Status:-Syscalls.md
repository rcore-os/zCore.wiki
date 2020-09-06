## The map of zircon sycall and zCore syscall 



## 基于zircon 2020.06.10
### Total number of syscalls
- Total = 153  
### Completeness of syscalls
- 100% Finished （已经完成） = 61  
- XX%  0<XX<100% (部分完成/不完善) = 31 
- 0%  （完全没做）= 61  


| Status | Description         |
| ------ | ------------------- |
| ✅     | 已经完成             |
| ⚠️      | 部分完成             |
| ？     | 不完善               |
|        | 完全没做             |

- “已经完成”表示通过了基本测试集。  
- “部分完成”/“不完善”有bug或实现不全，不能通过基本测试集
- “完全没做”等待认领  

即使已经完成的，也可能有错误。如果发现错误、请通过issues/PR方式提供信息。 谢谢！  

## 内核对象划分

<div style="clear:both"></div>

<div style="float:left;">

Old 

| syscall type | count |
|--|--|
| Handles | 4 |
| Objects | 10 |
| Threads | 5 |
| Processes | 5 |
| Jobs | 3 |
| Tasks | 3 |
| Profiles | 1 |
| Exceptions | 2 |
| Channels | 6 |
| Sockets | 4 |
| Stream | 6 |
| Fifos | 3 |
| Events and Event Pairs | 3 |
| Ports | 4 |
| Futexes | 3 |
| Virtual Memory Objects (VMOs) | 10 |
| Virtual Memory Address Regions (VMARs) | 6 |
| Userspace Pagers | 5 |
| Cryptographically Secure RNG | 2 |
| Time | 7 |
| Timers | 3 |
| Hypervisor guests | 2 |
| Virtual CPUs | 6 |
| Global system information | 5 |
| Debug Logging | 6 |
| Multi-function | 2 |
| System | 3 |
| DDK | 14 |
| Display drivers | 2 |
| Tracing | 4 |
| Others/Work in progress | 14 |

共31个Object syscall 

total = 153
</div>
<div style="float:left;padding:1%">
</div>

<div style="float:left;">

2020 08 31

| syscall type | count |
|--|--|
| Handles | 4 |
| Objects | 10 |
| Threads | 5 |
| Processes | 5 |
| Jobs | 3 |
| Tasks | 3 |
| Profiles | 1 |
| Exceptions | 2 |
| Channels | 7 |
| Sockets | 4 |
| Stream | 6 |
| Fifos | 3 |
| Events and Event Pairs | 3 |
| Ports | 4 |
| Futexes | 3 |
| Virtual Memory Objects (VMOs) | 10 |
| Virtual Memory Address Regions (VMARs) | 6 |
| Userspace Pagers | 5 |
| Cryptographically Secure RNG | 2 |
| Time | 7 |
| Timers | 3 |
| Hypervisor guests | 2 |
| Virtual CPUs | 6 |
| Global system information | 5 |
| Debug Logging | 6 |
| Multi-function | 2 |
| System | 3 |
| DDK | 14 |
| Display drivers | 2 |
| Tracing | 4 |
| Others/Work in progress | 14 |

共31个Object syscall 

total = 154
</div>
<div style="float:left;padding:1%"></div>

<div style="float:left;">

变化

| syscall type | diff |
|--------------|------|
| Channels     | +1   |

</div>
<div style="clear:both"></div>


## Syscall

<div style="clear:both"></div>

<div style="float:left;">

### Handles  (4/4)

| id | zircon syscall | description | zcore |
|--|--|--|--|
| 1 | handle_close | close a handle | ✅ |
| 2 | handle_close_many | close several handles | ✅ |
| 3 | handle_duplicate | create a duplicate handle (optionally with reduced rights) | ✅ |
| 4 | handle_replace | create a new handle (optionally with reduced rights) and destroy the old one | ✅ |

### Objects  (3/10)
| id | zircon syscall | description | zcore |
|--|--|--|--|
| 5 | object_get_child | find the child of an object by its koid | ⚠️ |
| 6 | object_get_info | obtain information about an object | ⚠️ |
| 7 | object_get_property | read an object property | ⚠️ |
| 8 | object_set_profile | apply a profile to a thread |  |
| 9 | object_set_property | modify an object property | ⚠️ |
| 10 | object_signal | set or clear the user signals on an object | ⚠️ |
| 11 | object_signal_peer | set or clear the user signals in the opposite end | ✅ |
| 12 | object_wait_many | wait for signals on multiple objects | ⚠️ |
| 13 | object_wait_one | wait for signals on one object | ✅ |
| 14 | object_wait_async | asynchronous notifications on signal change | ✅ |

### Threads  (2/5)
| id | zircon syscall | description | zcore |
|--|--|--|--|
| 15 | thread_create |  | ✅ |
| 16 | thread_exit |  | ⚠️ |
| 17 | thread_read_state |  |
| 18 | thread_start |  | ✅ |
| 19 | thread_write_state |  | ⚠️ |

### Processes  (2/5)
| id | zircon syscall       | description | zcore |
|----|----------------------|-------------|-------|
| 20 | process_create       |             | ✅    |
| 21 | process_read_memory  |             | ✅
| 22 | process_start        |             | ✅    |
| 23 | process_write_memory |             | ✅
| 24 | process_exit         |             | ⚠️    |
                             
### Jobs (1/3)
| id | zircon syscall   | description | zcore |
|----|------------------|-------------|-------|
| 25 | job_create       |             | ✅    |
| 26 | job_set_critical |             | ⚠️    |
| 27 | job_set_policy   |             | ⚠️    |
                           
### Tasks  (1/3)
| id | zircon syscall                | description | zcore |
|----|-------------------------------|-------------|-------|
| 28 | task_create_exception_channel |             | ⚠️    |
| 29 | task_kill                     |             |
| 30 | task_suspend                  |             | ✅？  |
                            
### Profiles 
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 31 | profile_create |             |
                              
### Exceptions  
| id | zircon syscall        | description | zcore |
|----|-----------------------|-------------|-------|
| 32 | exception_get_thread  |             |
| 33 | exception_get_process |             |
                           
### Channels  (4/6)
| id | zircon syscall    | description | zcore |
|----|-------------------|-------------|-------|
| 34 | channel_call      |             | ✅？  |
| 35 | channel_create    |             | ✅    |
| 36 | channel_read      |             | ✅    |
| 37 | channel_read_etc  |             | ⚠️
| 38 | channel_write     |             | ✅    |
| 39 | channel_write_etc |             | ⚠️
                           
### Sockets  (4/4)
| id | zircon syscall  | description | zcore |
|----|-----------------|-------------|-------|
| 40 | socket_create   |             | ✅    |
| 41 | socket_read     |             | ✅    |
| 42 | socket_shutdown |             | ✅    |
| 43 | socket_write    |             | ✅    |
                             
### Stream     
| id | zircon syscall   | description | zcore |
|----|------------------|-------------|-------|
| 44 | stream_create    |             |
| 45 | stream_readv     |             |
| 46 | stream_readv_at  |             |
| 47 | stream_writev    |             |
| 48 | stream_writev_at |             |
| 49 | stream_seek      |             |
                            
### Fifos           
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 50 | fifo_create    |             | ⚠️
| 51 | fifo_read      |             | ⚠️
| 52 | fifo_write     |             | ⚠️
                       
### Events and Event Pairs  (1/3)
| id | zircon syscall   | description | zcore |
|----|------------------|-------------|-------|
| 53 | event_create     |             | ✅    |
| 54 | eventpair_create |             | ⚠️
| 55 | system_get_event |             |

### Ports  (3/4)
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 56 | port_create    |             | ✅    |
| 57 | port_queue     |             | ⚠️
| 58 | port_wait      |             | ✅    |
| 59 | port_cancel    |             | 
               
### Futexes (2/3)
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 60 | futex_wait     |             | ✅    |
| 61 | futex_wake     |             | ✅    |
| 62 | futex_requeue  |             | ⚠️
                         
### Virtual Memory Objects (VMOs)  (5/10)
| id | zircon syscall | description | zcore |
|--|--|--|--|
| 63 | vmo_create |  | ✅ |
| 64 | vmo_read |  | ✅ |
| 65 | vmo_write |  | ⚠️ |
| 66 | vmo_create_child |  | ⚠️ |
| 67 | vmo_get_size |  | ⚠️ |
| 68 | vmo_set_size |  | ✅ |
| 69 | vmo_op_range |  | ⚠️ |
| 70 | vmo_replace_as_executable |  | ✅ |
| 71 | vmo_create_physical | create a VM object referring to a specific contiguous range of physical memory | ✅ |
| 72 | vmo_set_cache_policy |  | ⚠️ |

### Virtual Memory Address Regions (VMARs)  (4/6)
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 73 | vmar_allocate  |             | ✅    |
| 74 | vmar_map       |             | ✅    |
| 75 | vmar_unmap     |             | ✅    |
| 76 | vmar_protect   |             | ⚠️
| 77 | vmar_op_range  |             |
| 78 | vmar_destroy   |             | ✅    |

### Userspace Pagers             
| id | zircon syscall     | description | zcore |
|----|--------------------|-------------|-------|
| 79 | pager_create       |             |
| 80 | pager_create_vmo   |             |
| 81 | pager_detach_vmo   |             |
| 82 | pager_supply_pages |             |
| 83 | pager_op_range     |             |

### Cryptographically Secure RNG  
| id | zircon syscall    | description | zcore |
|----|-------------------|-------------|-------|
| 84 | cprng_add_entropy |             |
| 85 | cprng_draw        |             |
         
### Time  (1/7)
| id | zircon syscall      | description | zcore |
|----|---------------------|-------------|-------|
| 86 | nanosleep           |             | ⚠️
| 87 | clock_get           |             | ⚠️
| 88 | clock_get_monotonic |             | ✅
| 89 | ticks_get           |             |
| 90 | ticks_per_second    |             |
| 91 | deadline_after      |             |
| 92 | clock_adjust        |             | ⚠️
                                
### Timers  (3/3)
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 93 | timer_create   |             | ✅    |
| 94 | timer_set      |             | ✅    |
| 95 | timer_cancel   |             | ✅    |
                          
### Hypervisor guests  
| id | zircon syscall | description | zcore |
|----|----------------|-------------|-------|
| 96 | guest_create   |             | ✅
| 97 | guest_set_trap |             | ✅
                    
### Virtual CPUs           
| id  | zircon syscall      | description | zcore |
|-----|---------------------|-------------|-------|
| 98  | vcpu_create         |             | ✅
| 99  | vcpu_resume         |             | ✅
| 100 | vcpu_interrupt      |             | ✅
| 101 | vcpu_read_state     |             | ✅
| 102 | vcpu_write_state    |             | ✅
| 103 | interrupt_bind_vcpu |             |
                
### Global system information  
| id  | zircon syscall              | description | zcore |
|-----|-----------------------------|-------------|-------|
| 104 | system_get_dcache_line_size |             |
| 105 | system_get_features         |             |
| 106 | system_get_num_cpus         |             |
| 107 | system_get_physmem          |             |
| 108 | system_get_version_string   |             |
            
### Debug Logging  (1/6)
| id  | zircon syscall     | description | zcore |
|-----|--------------------|-------------|-------|
| 109 | debuglog_create    |             | ✅    |
| 110 | debuglog_write     |             | ⚠️
| 111 | debuglog_read      |             |
| 112 | debug_read         |             |
| 113 | debug_write        |             |
| 114 | debug_send_command |             |

### Multi-function 
| id  | zircon syscall                      | description | zcore |
|-----|-------------------------------------|-------------|-------|
| 115 | vmar_unmap_handle_close_thread_exit |             |
| 116 | futex_wake_handle_close_thread_exit |             |
                        
### System     
| id  | zircon syscall           | description | zcore |
|-----|--------------------------|-------------|-------|
| 117 | system_mexec             |             |
| 118 | system_mexec_payload_get |             |
| 119 | system_powerctl          |             |

### DDK  (11/14)                                 
| id  | zircon syscall         | description | zcore |
|-----|------------------------|-------------|-------|
| 120 | bti_create             |             | ✅    |
| 121 | bti_pin                |             | ✅    |
| 122 | bti_release_quarantine |             | ✅    |
| 123 | cache_flush            |             |
| 124 | interrupt_ack          |             | ✅    |
| 125 | interrupt_bind         |             | ✅    |
| 126 | interrupt_create       |             | ✅    |
| 127 | interrupt_destroy      |             | ✅    |
| 128 | interrupt_trigger      |             | ✅    |
| 129 | interrupt_wait         |             | ✅    |
| 130 | iommu_create           |             | ✅    |
| 131 | pmt_unpin              |             | ✅    |
| 132 | resource_create        |             |
| 133 | smc_call               |             |

### Display drivers  
| id  | zircon syscall        | description | zcore |
|-----|-----------------------|-------------|-------|
| 134 | framebuffer_get_info  |             |
| 135 | framebugger_set_range |             |

### Tracing               
| id  | zircon syscall | description | zcore |
|-----|----------------|-------------|-------|
| 136 | ktrace_control |             |
| 137 | ktrace_read    |             |
| 138 | ktrace_write   |             |
| 139 | mtrace_control |             |


### Others/Work in progress  (10/14)               
| id  | zircon syscall            | description | zcore |
|-----|---------------------------|-------------|-------|
| 140 | ioports_release           |             |
| 141 | pc_firmware_tables        |             | ⚠️
| 142 | pci_add_subtract_io_range |             | ✅
| 143 | pci_cfg_pio_rw            |             | ✅
| 144 | pci_config_read           |             | ✅
| 145 | pci_config_write          |             | ✅
| 146 | pci_enable_bus_master     |             | ✅
| 147 | pci_get_bar               |             | ✅
| 148 | pci_get_nth_device        |             | ✅
| 149 | pci_init                  |             | ✅
| 150 | pci_map_interrupt         |             | ✅
| 151 | pci_query_irq_mode        |             | ✅
| 152 | pci_reset_device          |             |
| 153 | pci_set_irq_mode          |             |

</div>
<div style="float:left;padding:1%">
</div>

<div style="float:left;">

# Zircon System Calls
## Handles
+ [handle_close](handle_close.md) - close a handle
+ [handle_close_many](handle_close_many.md) - close several handles
+ [handle_duplicate](handle_duplicate.md) - create a duplicate handle (optionally with reduced rights)
+ [handle_replace](handle_replace.md) - create a new handle (optionally with reduced rights) and destroy the old one
## Objects
+ [object_get_child](object_get_child.md) - find the child of an object by its koid
+ [object_get_info](object_get_info.md) - obtain information about an object
+ [object_get_property](object_get_property.md) - read an object property
+ [object_set_profile](object_set_profile.md) - apply a profile to a thread
+ [object_set_property](object_set_property.md) - modify an object property
+ [object_signal](object_signal.md) - set or clear the user signals on an object
+ [object_signal_peer](object_signal_peer.md) - set or clear the user signals in the opposite end
+ [object_wait_many](object_wait_many.md) - wait for signals on multiple objects
+ [object_wait_one](object_wait_one.md) - wait for signals on one object
+ [object_wait_async](object_wait_async.md) - asynchronous notifications on signal change
## Threads
+ [thread_create](thread_create.md) - create a new thread within a process
+ [thread_exit](thread_exit.md) - exit the current thread
+ [thread_read_state](thread_read_state.md) - read register state from a thread
+ [thread_start](thread_start.md) - cause a new thread to start executing
+ [thread_write_state](thread_write_state.md) - modify register state of a thread
## Processes
+ [process_create](process_create.md) - create a new process within a job
+ [process_read_memory](process_read_memory.md) - read from a process's address space
+ [process_start](process_start.md) - cause a new process to start executing
+ [process_write_memory](process_write_memory.md) - write to a process's address space
+ [process_exit](process_exit.md) - exit the current process
## Jobs
+ [job_create](job_create.md) - create a new job within a job
+ [job_set_critical](job_set_critical.md) - set a process as critical to a job
+ [job_set_policy](job_set_policy.md) - modify policies for a job and its descendants
## Tasks (Thread, Process, or Job)
+ [task_create_exception_channel](task_create_exception_channel.md) - create an exception channel on a task
+ [task_kill](task_kill.md) - cause a task to stop running
+ [task_suspend](task_suspend.md) - cause a task to be suspended
## Profiles
+ [profile_create](profile_create.md) - create a new profile object
## Exceptions
+ [exception_get_thread](exception_get_thread.md) - create a handle for the exception thread
+ [exception_get_process](exception_get_process.md) - create a handle for the exception process
## Channels
+ [channel_call](channel_call.md) - synchronously send a message and receive a reply
+ [channel_call_etc](channel_call_etc.md) - synchronously send a message and receive a reply with handle information
+ [channel_create](channel_create.md) - create a new channel
+ [channel_read](channel_read.md) - receive a message from a channel
+ [channel_read_etc](channel_read_etc.md) - receive a message from a channel with handle information
+ [channel_write](channel_write.md) - write a message to a channel
+ [channel_write_etc](channel_write_etc.md) - write a message to the channel and modify the handles
## Sockets
+ [socket_create](socket_create.md) - create a new socket
+ [socket_read](socket_read.md) - read data from a socket
+ [socket_shutdown](socket_shutdown.md) - prevent reading or writing
+ [socket_write](socket_write.md) - write data to a socket
## Stream
+ [zx_stream_create()](stream_create.md) - create a stream from a VMO
+ [zx_stream_readv()](stream_readv.md) - read data from the stream at the current seek offset
+ [zx_stream_readv_at()](stream_readv_at.md) - read data from the stream at a given offset
+ [zx_stream_writev()](stream_writev.md) - write data to the stream at the current seek offset
+ [zx_stream_writev_at()](stream_writev_at.md) - write data to the stream at a given offset
+ [zx_stream_seek()](stream_seek.md) - modify the current seek offset of the stream
## Fifos
+ [fifo_create](fifo_create.md) - create a new fifo
+ [fifo_read](fifo_read.md) - read data from a fifo
+ [fifo_write](fifo_write.md) - write data to a fifo
## Events and Event Pairs
+ [event_create](event_create.md) - create an event
+ [eventpair_create](eventpair_create.md) - create a connected pair of events
+ [system_get_event](system_get_event.md) - retrieve a handle to a system event
## Ports
+ [port_create](port_create.md) - create a port
+ [port_queue](port_queue.md) - send a packet to a port
+ [port_wait](port_wait.md) - wait for packets to arrive on a port
+ [port_cancel](port_cancel.md) - cancel notifications from async_wait
## Futexes
+ [futex_wait](futex_wait.md) - wait on a futex
+ [futex_wake](futex_wake.md) - wake waiters on a futex
+ [futex_requeue](futex_requeue.md) - wake some waiters and requeue other waiters
## Virtual Memory Objects (VMOs)
+ [vmo_create](vmo_create.md) - create a new vmo
+ [vmo_read](vmo_read.md) - read from a vmo
+ [vmo_write](vmo_write.md) - write to a vmo
+ [vmo_create_child](vmo_create_child.md) - creates a child of a vmo
+ [vmo_get_size](vmo_get_size.md) - obtain the size of a vmo
+ [vmo_set_size](vmo_set_size.md) - adjust the size of a vmo
+ [vmo_op_range](vmo_op_range.md) - perform an operation on a range of a vmo
+ [vmo_replace_as_executable](vmo_replace_as_executable.md) - add execute rights to a vmo
+ [vmo_create_physical](vmo_create_physical.md) - create a VM object referring to a specific contiguous range of physical memory
+ [vmo_set_cache_policy](vmo_set_cache_policy.md) - set the caching policy for pages held by a VMO
## Virtual Memory Address Regions (VMARs)
+ [vmar_allocate](vmar_allocate.md) - create a new child VMAR
+ [vmar_map](vmar_map.md) - map a VMO into a process
+ [vmar_unmap](vmar_unmap.md) - unmap a memory region from a process
+ [vmar_protect](vmar_protect.md) - adjust memory access permissions
+ [vmar_op_range](vmar_op_range.md) - perform an operation on VMOs mapped into a range of a VMAR
+ [vmar_destroy](vmar_destroy.md) - destroy a VMAR and all of its children
## Userspace Pagers
+ [pager_create](pager_create.md) - create a new pager object
+ [pager_create_vmo](pager_create_vmo.md) - create a pager owned vmo
+ [pager_detach_vmo](pager_detach_vmo.md) - detaches a pager from a vmo
+ [pager_supply_pages](pager_supply_pages.md) - supply pages into a pager owned vmo
+ [pager_op_range](pager_op_range.md) - perform an operation on a range of a pager owned vmo
## Cryptographically Secure RNG
+ [cprng_add_entropy](cprng_add_entropy.md)
+ [cprng_draw](cprng_draw.md)
## Time
+ [nanosleep](nanosleep.md) - sleep for some number of nanoseconds
+ [clock_get](clock_get.md) - read a system clock
+ [clock_get_monotonic](clock_get_monotonic.md) - read the monotonic system clock
+ [ticks_get](ticks_get.md) - read high-precision timer ticks
+ [ticks_per_second](ticks_per_second.md) - read the number of high-precision timer ticks in a second
+ [deadline_after](deadline_after.md) - Convert a time relative to now to an absolute deadline
+ [clock_adjust](clock_adjust.md)
## Timers
+ [timer_create](timer_create.md) - create a timer object
+ [timer_set](timer_set.md) - start a timer
+ [timer_cancel](timer_cancel.md) - cancel a timer
## Hypervisor guests
+ [guest_create](guest_create.md) - create a hypervisor guest
+ [guest_set_trap](guest_set_trap.md) - set a trap in a hypervisor guest
## Virtual CPUs
+ [vcpu_create](vcpu_create.md) - create a virtual cpu
+ [vcpu_resume](vcpu_resume.md) - resume execution of a virtual cpu
+ [vcpu_interrupt](vcpu_interrupt.md) - raise an interrupt on a virtual cpu
+ [vcpu_read_state](vcpu_read_state.md) - read state from a virtual cpu
+ [vcpu_write_state](vcpu_write_state.md) - write state to a virtual cpu
+ [interrupt_bind_vcpu](interrupt_bind_vcpu.md) - Bind an interrupt object to a VCPU
## Global system information
+ [system_get_dcache_line_size](system_get_dcache_line_size.md)
+ [system_get_features](system_get_features.md) - get hardware-specific features
+ [system_get_num_cpus](system_get_num_cpus.md) - get number of CPUs
+ [system_get_physmem](system_get_physmem.md) - get physical memory size
+ [system_get_version_string](system_get_version_string.md) - get version string
## Debug Logging
+ [debuglog_create](debuglog_create.md) - create a kernel managed debuglog reader or writer
+ [debuglog_write](debuglog_write.md) - write log entry to debuglog
+ [debuglog_read](debuglog_read.md) - read log entries from debuglog
+ [debug_read](debug_read.md) - TODO(fxbug.dev/32938)
+ [debug_write](debug_write.md) - TODO(fxbug.dev/32938)
+ [debug_send_command](debug_send_command.md) - TODO(fxbug.dev/32938)
## Multi-function
+ [vmar_unmap_handle_close_thread_exit](vmar_unmap_handle_close_thread_exit.md) - three-in-one
+ [futex_wake_handle_close_thread_exit](futex_wake_handle_close_thread_exit.md) - three-in-one
## System
+ [system_mexec](system_mexec.md) - Soft reboot the system with a new kernel and bootimage
+ [system_mexec_payload_get](system_mexec_payload_get.md) - Return a ZBI containing ZBI entries necessary to boot this system
+ [system_powerctl](system_powerctl.md)
## DDK
+ [bti_create](bti_create.md) - create a new bus transaction initiator
+ [bti_pin](bti_pin.md) - pin pages and grant devices access to them
+ [bti_release_quarantine](bti_release_quarantine.md) - releases all quarantined PMTs
+ [cache_flush](cache_flush.md) - Flush CPU data and/or instruction caches
+ [interrupt_ack](interrupt_ack.md) - Acknowledge an interrupt object
+ [interrupt_bind](interrupt_bind.md) - Bind an interrupt object to a port
+ [interrupt_create](interrupt_create.md) - Create a physical or virtual interrupt object
+ [interrupt_destroy](interrupt_destroy.md) - Destroy an interrupt object
+ [interrupt_trigger](interrupt_trigger.md) - Trigger a virtual interrupt object
+ [interrupt_wait](interrupt_wait.md) - Wait on an interrupt object
+ [iommu_create](iommu_create.md) - create a new IOMMU object in the kernel
+ [pmt_unpin](pmt_unpin.md) - unpin pages and revoke device access to them
+ [resource_create](resource_create.md) - create a resource object
+ [smc_call](smc_call.md) - Make an SMC call from user space
## Display drivers
+ [framebuffer_get_info](framebuffer_get_info.md)
+ [framebugger_set_range](framebuffer_set_range.md)
## Tracing
+ [ktrace_control](ktrace_control.md)
+ [ktrace_read](ktrace_read.md)
+ [ktrace_write](ktrace_write.md)
+ [mtrace_control](mtrace_control.md)
## Others/Work in progress
+ [ioports_release](ioports_release.md)
+ [pc_firmware_tables](pc_firmware_tables.md)
+ [pci_add_subtract_io_range](pci_add_subtract_io_range.md)
+ [pci_cfg_pio_rw](pci_cfg_pio_rw.md)
+ [pci_config_read](pci_config_read.md)
+ [pci_config_write](pci_config_write.md)
+ [pci_enable_bus_master](pci_enable_bus_master.md)
+ [pci_get_bar](pci_get_bar.md)
+ [pci_get_nth_device](pci_get_nth_device.md)
+ [pci_init](pci_init.md)
+ [pci_map_interrupt](pci_map_interrupt.md)
+ [pci_query_irq_mode](pci_query_irq_mode.md)
+ [pci_reset_device](pci_reset_device.md)
+ [pci_set_irq_mode](pci_set_irq_mode.md)


</div>

<div style="clear:both"></div>