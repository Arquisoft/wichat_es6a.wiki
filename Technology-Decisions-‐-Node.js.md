# Node.js

## Rationale
We decided to use Node.js for the backend of the application because it allows us to maintain a unified JavaScript stack across both frontend and backend. Node.js is event-driven and non-blocking, making it well-suited for building scalable network applications. It also integrates seamlessly with modern JavaScript frameworks and libraries.

## Advantages
- Enables full-stack development using a single language (JavaScript).
- Large and active community with plenty of reusable packages (npm).
- Efficient for handling concurrent requests thanks to its non-blocking I/O model.
- Fast development cycle and lightweight server-side execution.

## Disadvantages
- Not ideal for CPU-intensive tasks due to its single-threaded architecture.
- Callbacks and asynchronous code can be harder to manage and debug.
- Requires additional tools or frameworks to enforce architectural structure and conventions.
