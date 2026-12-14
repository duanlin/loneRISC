-运行模式-
按运行权限进行安全隔离的目的，分为 4 种运行模式，按权限由高到低划分为
Secure Monitor
Hypervisor Service
Operating System
Application

其中 Hypervisor Service 模式为可选模式，其他均为必选模式
可以读取 SCSR 寄存器的 CM 位来得知当前的运行模式

-启动时的初始运行模式-
初始模式固定是 Secure Monitor 模式，一般设计为难以篡改的片上 ROM 执行的形式
运行可信的启动代码，对后级 Hypervisor Service 或者 Operating System 进行安全验证
安全验证通过后将模式降级，控制权交给后级 Hypervisor Service 或者 Operating System

注：安全验证是可选的，但启动流程与无安全要求的情况应保持一致。

-运行模式的切换-
运行模式可以由高权限模式主动降级为低权限模式。
通过设置 SPSR PM 位，然后执行 sret 指令即可切换
低权限模式需要执行 scall 指令对高权限模式进行调用请求，以获得较高权限的功能服务

其中 Application 模式 执行 sscall 指令，请求 Operating System 模式的服务
其他运行模式执行 sscall 指令，请求当前自己运行模式的服务

低于 Secure Monitor 模式权限的模式执行 smcall 指令，请求 Secure Monitor 模式的服务
Secure Monitor 模式自己执行 smcall 指令，等效于运行 sscall 指令，请求自己模式的服务
低于 Hypervisor Service 模式权限的模式执行 hvcall 指令，请求 Hypervisor Service 模式的服务
Hypervisor Service 模式自己执行 hvcall 指令，等效于执行 sscall 指令，请求自己模式的服务
