1. CORS Explained
A CORS (Cross-Origin Resource Sharing) error happens when a browser blocks a request from a frontend app to a backend API that lives on a different origin. In a typical MERN stack application with separate client and server repositories, this occurs because your React app is trying to request data from an Express API. Even though both are your own apps, the browser treats them as different origins and requires the backend to allow communication by using special headers. If those headers are missing, the browser blocks access to the response even if the server sent it.

Two different strategies a developer could use to resolve CORS issues during local development are enabling CORS on the backend, or using a development proxy. Enabling CORS on the backend means configuring middleware to allow requests from your frontend. This directly tells the browser that your API trusts it. using a development proxy involves tools like Vite or Create React App to proxy API requests to your backend. Since the browser sees the request as the same origin, CORS doesn't get triggered.

2. Environment Management
It's considered a bad practice to hardcode API URLs directly into client-side React code because it makes your app inflexible and environment-dependent. When you move from development to production, you’d need to manually change URLs everywhere.

Environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package) side by letting you define different values for different environments without changing your code. On the client side, variables point to the correct backend. On the server side, packages load variables from a .env file. This keeps sensitive data separate from your codebase and makes deployments safer.

3. Data Fetching Trade-offs
Based on the resources and my own understanding, one key advantage of using axios over fetch for a complex application is its built-in handling of complex code. For example, axios automatically parses JSON responses but fetch requires manual checks.