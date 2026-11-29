# Mock Examination Answers- Window Programming



**1. Choosing the Right SDLC Model**



&#x20;**- T**he layers of software engineering are quality, focus, process, method and tools. The SDLC model is part of the Process layer.



A) Flight-control software: 

* Requirements are clear and fixed, which suits waterfall.
* Risk tolerance is near zero because a failure is catastrophic

&#x20;  -Spiral is risk-driven, with a risk analysis phase in every loop and is good for large, high-risk projects.

* Testing and verification must be planned from the start and nothing ships until it is proven safe.



B) Food-delivery startup app: Agile/Scrum or RAD.



* Requirements keep changing and Agile adapts to change.
* Risk tolerance is higher because a bug costs far less that in an aircraft.
* Testing happens with every sprint or on every prototype with users so feedback arrives early.

\-Fixed requirements and high risk lead to waterfall or spiral. Changing, customer-driven requirements lead to agile or RAD.



**2.** **The Hidden Trade-offs of Rapid Application Development (RAD)**



1. RAD skips heavy upfront planning so no full architecture is designed first.
2. The prototype keeps being extended until it becomes the final product so its foundation was never designed for growth. This builds up architectural debt.
3. Time-boxed delivery pushes out deep risk analysis so performance and failure cases go untested.
4. RAD also needs high user availability(users must be available to give feedback all the time) and skilled developers.
5. When the system grows it cannot scale or stay reliable and fixing it means costly rewrites. That is why RAD is not suitable for large-scale or mission-critical systems.



**3.** **Balancing DRY, KISS, YAGNI and Separation of Concerns**



Yes. DRY and Separation of Concerns push developers to split code into abstractions, classes and layers. If this is overdone the program gets structure it does not need.



**Example**:a program that only prints "Hello" is built with 5 classes and 2 interfaces. This violates: 

\-KISS because it is more complicated that it needs to be. 

\-YAGNI because it builds extra parts for features nobody asked for.



**4.** **The Economics of Testing and Code Quality**



\-Early(requirements/design): a mistake exists only on paper sp fixing it means fixing a document.

\-Later more code, tests and data are built on top of the mistake so it spreads and costs more to fix. Early defects compound into design and code flaws.

\-Waterfall tests late so bugs are found when they cost the most.

\-Test-Driven Development(TDD): tests are written first, catching bugs as the code is written.

\-Continuous Integration: code is merged and tested all the time so broken pieces show up within minutes.

\-Peer code reviews: another developer spots mistakes before they spread.



**Part 2: .NET Architecture, C#, and Windows Programming**



**5.** **MSIL, JIT, and the Platform Independence Paradox**



* MSIL is CPU-independent, and the JIT compiler turns it into machine code for the processor it runs on.
* But a traditional .NET Framework app also needs the CLR and class libraries to run and those only exist on windows so the app is platform-dependent.
* Mono is a third-party framework that provides the same runtime on other OS so the same .NET app can run on Linux and macOS too.



6\. **Managed vs. Unmanaged Code \& Language Interoperability**



\-Managed code runs inside the CLR which provides:

* garbage collection(memory is freed automatically so no leaks)
* type safety(data cannot be used in the wrong way)
* array bounds checking(no reading or writing past the end of an array)
* metadata that the CLR uses to check the code.

\-Unmanaged Win32 code has no memory protection or type safety which causes reliability and safety problems.

\-Language interoperability: C# and VB.NET both compile to the same MSIL and the CTS gives them the same set of types.

\-C# string and VB.NET String are the same type, System.String which derives from System.Object so data passes between the two parts without conflicts.



7\. **Solving "DLL Hell": Assemblies, Manifests, and Namespaces (Logical \& Conceptual)**



\-Problem: installing one app could overwrite a shared DLL and break another app.



* Assembly: the .exe/.dll package and unit of deployment, each assembly has a version number. 
* Manifests/metadata: the label inside an assembly that stores its version and dependencies so the CLR knows exactly which version and app needs.
* Strong names: a unique ID so assemblies never get mixed up, it is required to put an assembly in the GAC.
* GAC: the machine-wide store for shared assemblies, it keeps many versions side by side. private assemblies stay in the application's own folder.
* Namespace vs assembly:

\- A namespace is a logical grouping of classes and one namespace can span several assemblies

\- An assembly is a physical grouping a real .exe or .dll file that is deployed. 



8\. **Abstraction in Data Access: ADO.NET vs. Entity Framework \& LINQ (Analytical)**



\-Why ADO.NET was error-prone: the developer had to open connections manually, create DataSets and convert the data into .NET objects and back, every manual step is a place for mistakes.

* Entity Framework gains:

&#x20;- It is an ORM(object relational mapping) that automatically turns database tables into .NET objects.

&#x20;- It automates connections, queries and conversions so developers work at a higher level of abstraction.

&#x20;- LINQ lets developers write queries in C# itself using one style for SQL, XML and collections.

* Possible trade-offs: less control over the exact SQL that runs generated queries that can be slower than hand-written ones, extra overhead and a learning curve and harder debugging because the SQL is hidden.



9\. **Under the Hood of Event-Driven Programming (Conceptual \& Applied)**



A console app runs top to bottom and ends. In an event-driven app the flow of the program is determined by events.



1. Main() calls Application.Run(new Form1()) which starts the main loop, the app now waits instead of exiting.
2. The user clicks the button. The click is an event a signal that something has happened.
3. The main loop detects the event and the event listener responds by running the matching event handler.
4. The handler was bound to the event earlier: button1.Click += buton1\_Click;
5. A delegate(EventHandler) is the type-safe reference that holds the handler method. 

&#x20; -A lambda expression can be used instead of a named method: button1.Click += (s, e) => MessageBox.Show("hi");

6\. The handler runs then control returns to the main loop to wait for the next event.

&#x20;-Chain: click(event)->main loop notices->listener calls the bound handler(through the delegate)->handler runs->back to waiting.



**10.** **Designing Desktop Interfaces: SDI vs. MDI vs. Explorer (Applied Design)**



* Best interface Style:
1. Quick unit converter **SDI:** A simple, single-task app with one form like the calculator.
2. Financial spreadsheet editor **MDI:** One parent window contains multiple child windows like Word and Excel.
3. Employee directory **Explorer Interface:** A TreeView on the left shows the hierarchy and a ListView shows the details of the selected node.



&#x20; - When the MDI parent Form Closes all of its child forms are closed with it because MDI has a parent-child relationship and the children display inside the parent's boundaries.



Container controls:

**-P**anel: groups controls together and can scroll.

**-G**roupBox: groups related controls under a caption.

\-TabControl: separate pages in one area.

\-SplitContainer: two resizable panes, in the Explorer app, the TreeView goes in the left pane and the ListView in the right pane.

