General Programming
1 Opisati standardnu arhitekturu racunara.
- In computer engineering, computer architecture is a set of rules and methods that describe the functionality,
organization, and implementation of computer systems. Some definitions of architecture define it as describing
the capabilities and programming model of a computer but not a particular implementation.[1] In other
definitions computer architecture involves instruction set architecture design, microarchitecture design, logic
design, and implementation.[2]
2 Navesti tipove memorija koje su u upotrebi pri radu racunara.
- Physical Memory
Physical memory is the total amount of memory installed in the computer. For example, if the computer has two
1 GB memory modules installed, it has a total of 2GB of physical memory.
- Flash Memory:-
Flash memory is the high-density device. It is a non-volatile memory. It is fast in reading and writing data. This
is because it writes data in chunks or blocks. Flash memory is an electrically re-programmable device. The
contents from the flash memory are erased in blocks and not in bytes. The block size can range from 256 bytes to
16 KB. Flash memory can replace hard disk in portable computers.
- Cache Memory
Cache memory is a small and fast memory which is placed between the CPU and main memory. It is accessed at
a very high speed than the system memory. As a result, the programs which access the same data or instructions
over and over run faster. The CPU does not have to traverse to the main memory to get the data. It will first
access the cache to find the data. Figure 2.6 shows the structure of cache memory.
3 Opisati ciklus izvrsavanja instrukcija u procesoru.
- Upotreba ciklusa
Cycles used in the processor during the processor cycle are:
IP (Processor) (PC) - An incremental counter that records the memory address of the instruction that the next
needs to be executed.
Memory Address Register (MAR) - keeps the address of the block of memories to be read or recorded.
Memory Data Recorder (MDR) - a two-way register that contains data retrieved from the memory (and ready to
process them) or contains data waiting to be stored in the memory.
Instructions Register (IR) - We hold the instruction field that is just taken from the memory.
Control Unit (CU) - decodes the instruction of the program in the IR, selects mixed resources such as the source
data register and certain arithmetic data, and coordinates the activation of such data.
Arithmetic-logical unit (ALU) - performs mathematical and logical operations.
Each processor can have different cycles based on a different set of instructions, but it will be similar to the
following cycle:
Â Â Â Â 1. Download instructions
The following instruction is taken from the memory address currently stored in the IP (Processor) (PC), and
stored in the instruction register (IR). At the end of the download operation, the PC points to the following
instructions to be read in the next cycle.
Â Â Â Â 2. Decoding the instruction
The decoder interprets the instruction. During this cycle, the instruction within the IR (instruction register) was
decoded.
Â Â Â Â 3. In the case of a memory instruction (direct or indirect), the execution phase will be in the next time.
If the instruction has an indirect approach, the effective address is read from the main memory, and any required
data is taken from the main memory to be processed and then put in the data registers (Tact: T3). If the
instruction is direct, nothing has been done at that time. If it is an I / O instruction or instruction of the registry,
the operation takes place on the clock.
Â Â Â Â 4. Execution of the instruction
The processor control unit passes the decoded information as a series of control signals to the relevant processor
functions units to perform the actions required by the instructions, such as reading values â€‹â€‹from registers,
passing through the ALU to perform mathematical or logical operations on them, and enter the result back to the
register. If the ALU is on, it sends the conditional signal back to the processor.
The generated result is stored in the main memory, or sent to an output device. Based on the state of any
feedback from the ALU, the program counter can be updated to another address from which the next instruction
will be downloaded.
The cycle is then repeated.
4 Sta se desava kada se na kucistu racunara pritisne "power" dugme?
- What is supposed to happen, is the computer powers on, which means that the motherboard and all parts fire up
(turn on) fans, drives, lights, what you should see is or hear a few beeps depending on what type of MB
(Motherboard) you have one, two, or no beeps. the POST (Power on Self test) then the cmos or bios kicks in
which is the machine talking to all of the parts that are configured to boot or start . If you get nothing then you
might have to check and make sure the the PS (Power Supply) works, some of the older oneâ€™s have a voltage
switch also sometimes memory or daughter cards can get unseated which could prevent a pc from powering on
after the cmos or bios loads and checks the hardware the OS (Operating System) should start if you have it
configured to do this.[
5 Sta se desava kada se pritisne tipka na tastaturi?
- It is the job of the operating system to handle the input from the hardware and provide those inputs to the
software applications. So, what happens after you press a key is as follows:
1. An electrical signal is sent to the computer from the keyboard. (see: Inside the Keyboard - How Computer
Keyboards Work ).
2. The operating system has a hardware driver, a program that works with a particular hardware device, to
accept the input from the keyboard.
3. The operating system also knows which program is waiting on the keyboard input because that program is
in an Input/Output (or I/O) wait state.
4. The operating system gives the keyboard character input to that program via a key down "event". The
application processes that event and does what it is supposed to with that key (like write it to the screen which
uses the OS again and another hardware driver!).
6 Sta je to `virtuelna memorija`?
- Virtual memory is a memory management capability of an OS that uses hardware and software to allow a
computer to compensate for physical memory shortages by temporarily transferring data from random access
memory (RAM) to disk storage. Virtual address space is increased using active memory in RAM and inactive
memory in hard disk drives (HDDs) to form contiguous addresses that hold both the application and its data.
7 Opisati razliku izmedju **process**-a i **thread**-a.
- Both processes and threads are independent sequences of execution. The typical difference is that threads (of
the same process) run in a shared memory space, while processes run in separate memory spaces.
Threads are an operating environment feature, rather than a CPU feature (though the CPU typically has
operations that make threads efficient).
Erlang uses the term "process" because it does not expose a shared-memory multiprogramming model. Calling
them "threads" would imply that they have shared memory.
8 Koja je razlika izmedju **multiprocessing**-a i **multithreading**-a?
- The benefits of multithreading can be gradually increased in multiprocessing environment as multithreading on
a multiprocessing system increases parallelism.
9 Sta je to **spooling**?
- Magnetic recording tape wound onto a spool may have contributed to the origin of the term
In computing, spooling is a specialized form of multi-programming for the purpose of copying data between
different devices. In contemporary systems[a] it is usually used for mediating between a computer application
and a slow peripheral, such as a printer. Spooling allows programs to "hand off" work to be done by the
peripheral and then proceed to other tasks, or do not begin until input has been transcribed. A dedicated program,
the spooler, maintains an orderly sequence of jobs for the peripheral and feeds it data at its own rate. Conversely,
for slow input peripherals, such as a card reader, a spooler can maintain a sequence of computational jobs
waiting for data, starting each job when all of the relevant input is available; see batch processing. The spool
itself refers to the sequence of jobs, or the storage area where they are held. In many cases the spooler is able to
drive devices at their full rated speed with minimal impact on other processing.
Spooling is a combination of buffering and queueing.
10 Opisati razliku izmedju **TCP/IP** i **UDP** protokola.
- Whether an application uses TCP or UDP is up to its developer, and the choice depends on what an application
needs. Most apps need the error-correction and robustness of TCP, but some applications need the speed and
reduced overhead of UDP. If you fire a network analysis tool like Wireshark, you can see the different types of
packets travelling back and forth.
Unless youâ€™re a network administrator or software developer, this shouldnâ€™t doesnâ€™t affect you too
much. If youâ€™re configuring your router or firewall software and youâ€™re not sure whether an application
uses TCP or UDP, you can generally select the â€oeBothâ€􀀀option to have your router or firewall apply the
same rule to both TCP and UDP traffic.
11 Koja je razlika izmedju **IP4** i **IP6** protokola?
- An IP address is binary numbers but can be stored as text for human readers. For example, a 32-bit numeric
address (IPv4) is written in decimal as four numbers separated by periods. Each number can be zero to 255. For
example, 1.160.10.240 could be an IP address.
IPv6 addresses are 128-bit IP address written in hexadecimal and separated by colons. An example IPv6 address
could be written like this: 3ffe:1900:4545:3:200:f8ff:fe21:67cf.
12 Sta je to **DNS**?
= Domain Name Servers (DNS) are the Internet's equivalent of a phone book. They maintain a directory of
domain names and translate them to Internet Protocol (IP) addresses.
This is necessary because, although domain names are easy for people to remember, computers or machines,
access websites based on IP addresses.
Information from all the domain name servers across the Internet are gathered together and housed at the Central
Registry. Host companies and Internet Service Providers interact with the Central Registry on a regular schedule
to get updated DNS information.
When you type in a web address, e.g., www.jimsbikes.com, your Internet Service Provider views the DNS
associated with the domain name, translates it into a machine friendly IP address (for example 216.168.224.70 is
the IP for jimsbikes.com) and directs your Internet connection to the correct website.
After you register a new domain name or when you update the DNS servers on your domain name, it usually
takes about 12-36 hours for the domain name servers world-wide to be updated and able to access the
information. This 36-hour period is referred to as propagation.
13 Sta se desava kada se u _Web browser_-u u _address bar_ unese https://www.google.rs/search?q=example i
pritisne `ENTER`?
- 1. You type maps.google.com into the address bar of your browser.
2. The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.
3. If the requested URL is not in the cache, ISPâ€™s DNS server initiates a DNS query to find the IP address
of the server that hosts maps.google.com.
4. Browser initiates a TCP connection with the server.
5. The browser sends an HTTP request to the web server.
6. The server handles the request and sends back a response.
7. The server sends out an HTTP response.
8. The browser displays the HTML content (for HTML responses which is the most common).
14 Sta je to **ephemeral port**?
- An ephemeral port is a short-lived transport protocol port for Internet Protocol (IP) communications. Ephemeral
ports are allocated automatically from a predefined range by the IP stack software. An ephemeral port is typically
used by the Transmission Control Protocol (TCP), User Datagram Protocol (UDP), or the Stream Control
Transmission Protocol (SCTP) as the port assignment for the client end of a clientâ€“server communication to a
well-known port on a server.
On servers, ephemeral ports may also be used as the port assignment on the server end of a communication. This
is done to continue communications with a client that initially connected to one of the server's well-known
service listening ports. File Transfer Protocol (FTP) and Remote Procedure Call (RPC) applications are two
protocols that can behave in this manner. Note that the term "server" here includes workstations running network
services that receive connections initiated from other clients (e.g. Remote Desktop Protocol).
The allocations are temporary and only valid for the duration of the communication session. After completion (or
timeout) of the communication session, the ports become available for reuse.[note 1] Since the ports are used on
a per request basis they are also called dynamic ports.
15 Sta je to **HTTPS**?
- Hyper Text Transfer Protocol Secure (HTTPS) is the secure version of HTTP, the protocol over which data is
sent between your browser and the website that you are connected to. The 'S' at the end of HTTPS stands for
'Secure'. It means all communications between your browser and the website are encrypted. HTTPS is often used
to protect highly confidential online transactions like online banking and online shopping order forms.
Web browsers such as Internet Explorer, Firefox and Chrome also display a padlock icon in the address bar to
visually indicate that a HTTPS connection is in effect.
16 Sta je to "kriptografija"?
- Cryptography is associated with the process of converting ordinary plain text into unintelligible text and
vice-versa. It is a method of storing and transmitting data in a particular form so that only those for whom it is
intended can read and process it. Cryptography not only protects data from theft or alteration, but can also be
used for user authentication.
17 Navesti osnovne elemente web security-ja.
- Essential Element #1
Active Sponsorship
A visible, executive advocate or management sponsor is crucial to the
success of any web application security initiative. Web application security
requires ongoing collaboration among the involved teams: business
leaders, IT leaders, development, operations, and security groups. Having
demonstrable leadership backing makes it easier to put that collaboration
in place and obtain necessary resources.
Essential Element #2
Development Discipline
Application security canâ€™t be bolted on, it has to be baked into the
development process and enforced at key milestones. Security should be
explicitly considered when the technical requirements of the application
are being defined, during coding, in the QA phase, and when applications
are put into production.
Essential Element #3
Developer Training
Thereâ€™s no way around it: secure coding is a skill unto itself that requires
developer training. When developers, server admins, and others build
and deploy applications, itâ€™s essential that they be aware of where security
flaws can come from. A recent study by the Ponemon Institute found that
more than half of the developers questioned had no formal training in
application security. Making applications resilient to attack is tough if you
donâ€™t know what to look for, even if youâ€™re equipped with the right tools
(which most organizations still are not).
Essential Element #4
Threat Modeling
Before you can protect your applications, data and other IT assets, you
have to understand the fundamentals behind a potential attack. In
particular, itâ€™s critical think about who might have the motive, opportunity,
and means to attack.
For example, would the data in your
application be of interest to foreign
governments, competitors, or criminals
for financial gain? Will your application be
accessed from public networks or limited to
tightly-controlled corporate environments?
What technologies will be needed (such as
authentication, encryption, data storage,
and integration with other systems) and
how might they be exploited? Threat models
bring this information together so that
developers can think ahead and design the
application from the start to be more secure.
Essential Element #5
Automated Testing
While a great many problems can be avoided by focusing on security
during development, some vulnerabilities will inevitably sneak in. This is
where having the right application security tools and technology makes a
huge difference.
Finding security problems in todayâ€™s web applications requires much more than just doing code
reviews. New generations of manual and automated tools now enable your developers, testers
and operations personnel to make apps more secure than ever before:
Static Application Security Testing (SAST)
tools examine the raw â€oestaticâ€􀀀application
code for specific types of programing
errors, such as: logic bombs, SQL injection,
buffer overruns, and other flaws. A
qualified analyst who is familiar with the
code and the business processes being
implemented typically examines the results.
This interactive review works particularly
well during development when analyzing
applications that are written in a support
language and can help pinpoint where
specific problems lie.
Dynamic Application Security Testing
(DAST) technologies analyze the output
of applications â€oedynamicallyâ€􀀀as theyâ€™re
running, interacting with apps the way an
attacker would. This makes it possible to
test for conditions that are only detectable
during actual use (such as issues resulting
from access control). DAST can be used on
apps written in any language, throughout
the appâ€™s lifecycle: in development, QA and
production. It also enables the infrastructure
underneath the web app to be tested, not
just the portions for which code is available.
Organizations that employ both approaches often use manual SAST tools to spot-check the
logic in their most important apps and automated DAST systems to repeatedly test the behavior.
Now, new cloud-based DAST systems enable you to test large numbers of applications in
a short period of time, without the costs or burdens of setting up on-premises software. This
makes it feasible for you to do ongoing testing of all your applications â€”not just a fewâ€”even
in live environments.
Essential Element #6
Attack Blocking
In the ideal world, applications would always be perfectly secure; realistically,
bugs happen and vulnerabilities inevitably appear. But fixing and deploying
changes to applications takes timeâ€”when it can be done at all.
During this time, your business or your
customers are open to attack. This is where
Web Application Firewalls (WAFs) come in:
they can give you time to fix problems by
automatically blocking certain web app
attacks, like Cross-Site Scripting.
WAFs sit in front of your web applications,
examining the HTTP traffic sent between
the userâ€™s browser and your application.
Requests and replies that look inappropriate
are blocked or modified. Unusual patterns,
such as malicious values attached to the end
of input strings, can be stripped out so that
applications only see valid input from the
user. WAFs can also be used to limit access
from undesirable or suspicious networks
and alter the way browsers and apps
communicate (for example, by adding the
Strict-Transport-Security header to instruct
browsers to always connect using encrypted
HTTPS sessions), all without having to make
changes in the application or reconfigure
each web server.
WAFs also can shield your organization
against vulnerabilities found in third-party
applications while vendors are working on
fixes. You can even use WAFs to protect your
business when using shared Software-asa-Service
(SaaS) applications whose terms
of service prohibit you from performing
vulnerability scans or whose vendors are not
fast enough in applying important security
fixes to their service.
18 Koji su glavni problemi _networking_-a?
19 Sta je to **Garbage Collector**?
- In computer science, garbage collection (GC) is a form of automatic memory management. The garbage
collector, or just collector, attempts to reclaim garbage, or memory occupied by objects that are no longer in use
by the program. Garbage collection was invented by John McCarthy around 1959 to simplify manual memory
management in Lisp.[1][2]
Garbage collection is often portrayed as the opposite of manual memory management, which requires the
programmer to specify which objects to deallocate and return to the memory system. However, many systems
use a combination of approaches, including other techniques such as stack allocation and region inference. Like
other memory management techniques, garbage collection may take a significant proportion of total processing
time in a program and, as a result, can have significant influence on performance. With good implementations,
enough memory, and depending on application, garbage collection can be faster than manual memory
management, while the opposite can also be true and has often been the case in the past with sub-optimal GC
algorithms.
Resources other than memory, such as network sockets, database handles, user interaction windows, and file and
device descriptors, are not typically handled by garbage collection. Methods used to manage such resources,
particularly destructors, may suffice to manage memory as well, leaving no need for GC. Some GC systems
allow such other resources to be associated with a region of memory that, when collected, causes the other
resource to be reclaimed; this is called finalization. Finalization may introduce complications limiting its
usability, such as intolerable latency between disuse and reclaim of especially limited resources, or a lack of
control over which thread performs the work of reclaiming.
20 Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?
- When a parameter is passed by reference, the caller and the callee use the same variable for the parameter. If
the callee modifies the parameter variable, the effect is visible to the caller's variable.
When a parameter is passed by value, the caller and callee have two independent variables with the same value.
If the callee modifies the parameter variable, the effect is not visible to the caller.
However, if the value in question is a mutable reference-type object or otherwise indirectly references other
values, then you can emulate call-by-reference in a call-by-value environment: if the callee modifies the object
(or other values pointed to by the object), those modifications are visible to the caller. But the emulation isn't
exactly the same, since only modifications to the object, not to the variable, are visible. This leads to contorted
explanations like "call by value where the value is a reference". This somewhat confusing state of affairs is how
many popular programming languages work today, and therefore people often confuse passing mutable objects
by value with call-by-reference.
21 Koja je razlika izmedju interpretera i kompajlera?
= In computer science, an interpreter is a computer program that directly executes, i.e. performs, instructions
written in a programming or scripting language, without requiring them previously to have been compiled into a
machine language program. An interpreter generally uses one of the following strategies for program execution:
A compiler is computer software that transforms computer code written in one programming language (the
source language) into another programming language (the target language). Compilers are a type of translator
that support digital devices, primarily computers. The name compiler is primarily used for programs that
translate source code from a high-level programming language to a lower level language (e.g., assembly
language, object code, or machine code) to create an executable program.
22 SOLID
- In object-oriented computer programming, the term SOLID is a mnemonic acronym for five design principles
intended to make software designs more understandable, flexible and maintainable. The principles are a subset of
many principles promoted by Robert C. Martin.[1][2][3] Though they apply to any object-oriented design, the
SOLID principles can also form a core philosophy for methodologies such as agile development or adaptive
software development.[3] The SOLID acronym was introduced by Michael Feathers.
23 DRY
- In software engineering, don't repeat yourself (DRY) is a principle of software development aimed at reducing
repetition of software patterns, replacing it with abstractions, or repetition of the same data, using data
normalization to avoid redundancy.
The DRY principle is stated as "Every piece of knowledge must have a single, unambiguous, authoritative
representation within a system". The principle has been formulated by Andy Hunt and Dave Thomas in their
book The Pragmatic Programmer. They apply it quite broadly to include "database schemas, test plans, the build
system, even documentation".[1] When the DRY principle is applied successfully, a modification of any single
element of a system does not require a change in other logically unrelated elements. Additionally, elements that
are logically related all change predictably and uniformly, and are thus kept in sync. Besides using methods and
subroutines in their code, Thomas and Hunt rely on code generators, automatic build systems, and scripting
languages to observe the DRY principle across layers.
24 KISS
- KISS is an acronym for "Keep it simple, stupid" as a design principle noted by the U.S. Navy in 1960.[1][2]
The KISS principle states that most systems work best if they are kept simple rather than made complicated;
therefore simplicity should be a key goal in design and unnecessary complexity should be avoided. The phrase
has been associated with aircraft engineer Kelly Johnson (1910â€“1990).[3] The term "KISS principle" was in
popular use by 1970.[4] Variations on the phrase include: "Keep it simple, silly", "keep it short and simple",
"keep it simple and straightforward",[5] "keep it small and simple" and "keep it stupid, simple".[6]
25 programske paradigme (procedularno programiranje, objektno orjentisano programiranje, funkcionalno
programiranje, deklerativno programiranje)
- Procedural programming is a programming paradigm that uses a linear or top-down approach. It relies on
procedures or subroutines to perform computations.
Procedural programming is also known as imperative programming.
Object-oriented programming (OOP) is a programming language model organized around objects rather than
"actions" and data rather than logic. Historically, a program has been viewed as a logical procedure that takes
input data, processes it, and produces output data.
Functional programming (often abbreviated FP) is the process of building software by composing pure functions,
avoiding shared state, mutable data, and side-effects. Functional programming is declarative rather than
imperative, and application state flows through pure functions. Contrast with object oriented programming,
where application state is usually shared and colocated with methods in objects.
Functional programming is a programming paradigm, meaning that it is a way of thinking about software
construction based on some fundamental, defining principles (listed above). Other examples of programming
paradigms include object oriented programming and procedural programming.
Declarative programming is when you write your code in such a way that it describes what you want to do, and
not how you want to do it. It is left up to the compiler to figure out the how.
Examples of declarative programming languages are SQL and Prolog.
26 abstract class vs interface
- An abstract class is a class that is declared abstractâ€”it may or may not include abstract methods. Abstract
classes cannot be instantiated, but they can be subclassed.
An abstract method is a method that is declared without an implementation (without braces, and followed by a
semicolon)
In computing, an interface is a shared boundary across which two or more separate components of a computer
system exchange information. The exchange can be between software, computer hardware, peripheral devices,
humans and combinations of these. Some computer hardware devices, such as a touchscreen, can both send and
receive data through the interface, while others such as a mouse or microphone may only provide an interface to
send data to a given system
27 virtual method
- The Virtual Modifier is used to mark that a method\property(ect) can be modified in a derived class by using
the override modifier.
https://stackoverflow.com/questions/622132/what-are-virtual-methods
28 static method vs instance method
- The basic paradigm in Java is that you write classes, and that those classes are instantiated. Instantiated objects
(an instance of a class) have attributes associated with them (member variables) that affect their behavior; when
the instance has its method executed it will refer to these variables.
However, all objects of a particular type might have behavior that is not dependent at all on member variables;
these methods are best made static. By being static, no instance of the class is required to run the method.
29 method overload vs override
- Method Overloading is a feature that allows a class to have more than one method having the same name, if
their argument lists are different. It is similar to constructor overloading in Java, that allows a class to have more
than one constructor having different argument lists.
letâ€™s get back to the point, when I say argument list it means the parameters that a method has: For example
the argument list of a method add(int a, int b) having two parameters is different from the argument list of the
method add(int a, int b, int c) having three parameters.
Method Override the method of a request based on a the X-HTTP-Method-Override header or custom query/post
parameter.
30 design patterns (singleton, factory, decorator)
- In software engineering, a design pattern is a general repeatable solution to a commonly occurring problem in
software design. A design pattern isn't a finished design that can be transformed directly into code. It is a
description or template for how to solve a problem that can be used in many different situations.
Creational design patterns
These design patterns are all about class instantiation. This pattern can be further divided into class-creation
patterns and object-creational patterns. While class-creation patterns use inheritance effectively in the
instantiation process, object-creation patterns use delegation effectively to get the job done.
Singleton
A class of which only a single instance can exist
Factory Method
Creates an instance of several derived classes
Structural design patterns
These design patterns are all about Class and Object composition. Structural class-creation patterns use
inheritance to compose interfaces. Structural object-patterns define ways to compose objects to obtain new
functionality.
Decorator
Add responsibilities to objects dynamically
31 Sta je to `unit testing`?
- In computer programming, unit testing is a software testing method by which individual units of source code,
sets of one or more computer program modules together with associated control data, usage procedures, and
operating procedures, are tested to determine whether they are fit for use.
Parameterized unit tests (PUTs) are tests that take parameters. Unlike traditional unit tests, which are usually
closed methods, PUTs take any set of parameters. PUTs have been supported by TestNG, JUnit and various
.NET test frameworks. Suitable parameters for the unit tests may be supplied manually or in some cases are
automatically generated by the test framework. Testing tools like QuickCheck exist to generate test inputs for
PUTs.
32 Sta je to Continuous Integration / Continuous Delivery? Kako se `unit testing` uklapa u CI/CD?
- Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared
repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect
problems early.
By integrating regularly, you can detect errors quickly, and locate them more easily.
Continuous Delivery is the ability to get changes of all typesâ€”including new features, configuration changes,
bug fixes and experimentsâ€”into production, or into the hands of users, safely and quickly in a sustainable way.
Our goal is to make deploymentsâ€”whether of a large-scale distributed system, a complex production
environment, an embedded system, or an appâ€”predictable, routine affairs that can be performed on demand.
We achieve all this by ensuring our code is always in a deployable state, even in the face of teams of thousands
of developers making changes on a daily basis. We thus completely eliminate the integration, testing and
hardening phases that traditionally followed â€oedev completeâ€􀀀􀼀waesl l as code freezes.
BONUS
Principles of Software Engineering
Separation of Concerns
Separation of concerns is a recognition of the need for human beings to work within a limited context. As
descibed by G. A. Miller [Miller56], the human mind is limited to dealing with approximately seven units of data
at a time. A unit is something that a person has learned to deal with as a whole - a single abstraction or concept.
Although human capacity for forming abstractions appears to be unlimited, it takes time and repetitive use for an
abstraction to become a useful tool; that is, to serve as a unit.
When specifying the behavior of a data structure component, there are often two concerns that need to be dealt
with: basic functionality and support for data integrity. A data structure component is often easier to use if these
two concerns are divided as much as posible into separate sets of client functions. It is certainly helful to clients
if the client documentation treats the two concerns separately. Further, implementation documentation and
algorithm descriptions can profit from separate treatment of basic algorithms and modifications for data integrity
and exception handling.
There is another reason for the importance of separation of concerns. Software engineers must deal with complex
values in attempting to optimize the quality of a product. From the study of algorithmic complexity, we can learn
an important lesson. There are often efficient algorithms for optimizing a single measurable quantity, but
problems requiring optimization of a combination of quantities are almost always NP-complete. Although it is
not a proven fact, most experts in complexity theory believe that NP-complete problems cannot be solved by
algorithms that run in polynomial time.
In view of this, it makes sense to separate handling of different values. This can be done either by dealing with
different values at different times in the software development process, or by structuring the design so that
responsibility for achieving different values is assigned to different components.
As an example of this, run-time efficiency is one value that frequently conflicts with other software values. For
this reason, most software engineers recommend dealing with efficiency as a separate concern. After the software
is design to meet other criteria, it's run time can be checked and analysed to see where the time is being spent. If
necessary, the portions of code that are using the greatest part of the runtime can be modified to improve the
runtime. This idea is described in depth in Ken Auer and Kent Beck's article "Lazy optimization: patterns for
efficient smalltalk programming" in [VCK96, pp 19-42].
Modularity
The principle of modularity is a specialization of the principle of separation of concerns. Following the principle
of modularity implies separating software into components according to functionality and responsibility. Parnas
[Parnas72] wrote one of the eariest papers discussing the considerations involved in modularization. A more
recent work, [WWW90], describes a responsibility-driven methodology for modularization in an object-oriented
context.
Abstraction
The principle of abstraction is another specialization of the principle of separation of concerns. Following the
principle of abstraction implies separating the behavior of software components from their implementation. It
requires learning to look at software and software components from two points of view: what it does, and how it
does it.
Failure to separate behavior from implementation is a common cause of unnecessary coupling. For example, it is
common in recursive algorithms to introduce extra parameters to make the recursion work. When this is done,
the recursion should be called through a non-recursive shell that provides the proper initial values for the extra
parameters. Otherwise, the caller must deal with a more complex behavior that requires specifying the extra
parameters. If the implementation is later converted to a non-recursive algorithm then the client code will also
need to be changed.
Design by contract is an important methodology for dealing with abstraction. The basic ideas of design by
contract are sketched by Fowler and Scott [FS97]. The most complete treatment of the methodology is given by
Meyer [Meyer92a].
Anticipation of Change
Computer software is an automated solution to a problem. The problem arises in some context, or domain that is
familiar to the users of the software. The domain defines the types of data that the users need to work with and
relationships between the types of data.
Software developers, on the other hand, are familiar with a technology that deals with data in an abstract way.
They deal with structures and algorithms without regard for the meaning or importance of the data that is
involved. A software developer can think in terms of graphs and graph algorithms without attaching concrete
meaning to vertices and edges.
Working out an automated solution to a problem is thus a learning experience for both software developers and
their clients. Software developers are learning the domain that the clients work in. They are also learning the
values of the client: what form of data presentation is most useful to the client, what kinds of data are crucial and
require special protective measures.
The clients are learning to see the range of possible solutions that software technology can provide. They are also
learning to evaluate the possible solutions with regard to their effectiveness in meeting the clients needs.
If the problem to be solved is complex then it is not reasonable to assume that the best solution will be worked
out in a short period of time. The clients do, however, want a timely solution. In most cases, they are not willing
to wait until the perfect solution is worked out. They want a reasonable solution soon; perfection can come later.
To develop a timely solution, software developers need to know the requirements: how the software should
behave. The principle of acticipation of change recognizes the complexity of the learning process for both
software developers and their clients. Preliminary requirements need to be worked out early, but it should be
possible to make changes in the requirements as learning progresses.
Coupling is a major obstacle to change. If two components are strongly coupled then it is likely that changing
one will not work without changing the other.
Cohesiveness has a positive effect on ease of change. Cohesive components are easier to reuse when
requirements change. If a component has several tasks rolled up into one package, it is likely that it will need to
be split up when changes are made.
Generality
The principle of generality is closely related to the principle of anticipation of change. It is important in
designing software that is free from unnatural restrictions and limitations. One excellent example of an unnatural
restriction or limitation is the use of two digit year numbers, which has led to the "year 2000" problem: software
that will garble record keeping at the turn of the century. Although the two-digit limitation appeared reasonable
at the time, good software frequently survives beyond its expected lifetime.
For another example where the principle of generality applies, consider a customer who is converting business
practices into automated software. They are often trying to satisfy general needs, but they understand and present
their needs in terms of their current practices. As they become more familiar with the possibilities of automated
solutions, they begin seeing what they need, rather than what they are currently doing to satisfy those needs. This
distinction is similar to the distinction in the principle of abstraction, but its effects are felt earlier in the software
development process.
Incremental Development
Fowler and Scott [FS97] give a brief, but thoughtful, description of an incremental software development
process. In this process, you build the software in small increments; for example, adding one use case at a time.
An incremental software development process simplifies verification. If you develop software by adding small
increments of functionality then, for verification, you only need to deal with the added portion. If there are any
errors detected then they are already partly isolated so they are much easier to correct.
A carefully planned incremental development process can also ease the handling of changes in requirements. To
do this, the planning must identify use cases that are most likely to be changed and put them towards the end of
the development process.
Consistency
The principle of consistency is a recognition of the fact that it is easier to do things in a familiar context. For
example, coding style is a consistent manner of laying out code text. This serves two purposes. First, it makes
reading the code easier. Second, it allows programmers to automate part of the skills required in code entry,
freeing the programmer's mind to deal with more important issues.
At a higher level, consistency involves the development of idioms for dealing with common programming
problems. Coplien [Coplien92] gives an excellent presentation of the use of idioms for coding in C++.
Consistency serves two purposes in designing graphical user interfaces. First, a consistent look and feel makes it
easier for users to learn to use software. Once the basic elements of dealing with an inteface are learned, they do
not have to be relearned for a different software application. Second, a consistent user interface promotes reuse
of the interace components. Graphical user interface systems have a collection of frames, panes, and other view
components that support the common look. They also have a collection of controllers for responding to user
input, supporting the common feel. Often, both look and feel are combined, as in pop-up menus and buttons.
These components can be used by any program.
Meyer [Meyer94c] applies the principle of consistency to object-oriented class libraries. As the available
libraries grow more and more complex it is essential that they be designed to present a consistent interface to the
client. For example, most data collection structures support adding new data items. It is much easier to learn to
use the collections if the name add is always used for this kind of operation.

BONUS LINKS
https://en.wikipedia.org/wiki/Scrum_(software_development)
https://try.github.io/levels/1/challenges/1
