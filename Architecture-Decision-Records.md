## Where should we store data?

1. Summary - In order to store user data between sessions, we decided to use the local storage API. 
2. Problem - When a user accesses our app over the web and uploads documents to convert to WYSIWYP notation, we would like for them to have access to these previously converted documents in the future when they return to the app. We do not want to require that users log in and would not like to associate this data with user accounts on a server. Instead we would like to store these recent files either locally within the browser or in a remote database entry associated with the client device. 
3. Constraints - For this storage component, the client would like for users to have access to the app and to previously converted files without the need to log into the site. With this constraint, it is possible to accomplish the storage and retrieval of recent files locally without requiring a backend data storage server. The client would like to simplify the app’s infrastructure wherever possible so as to reduce the barrier for community contribution and would prefer storage options that do not require paid services. The solution should also maintain a high level of cross platform compatibility so that both desktop and mobile platforms are compatible with the web app. 
4. Options 
    1. Cookies/IndexedDB 
        - Pros 
            - Data is easily accessible (no requests to the backend) 

        - Cons 
            - These APIs are less flexible than the local storage API 
            - The cookies API can only store around 80 KB of data 

    2. Local Storage API 
        - Pros 
            - Data is easily accessible (no requests to the backend) 
            - Exposes a relatively easy to use and flexible API 
            - The local storage API can store around 10 MB to 2.5 GB of data 
            - Supported by most browsers (97% of users) 

    3. Backend Storage 
        - Pros 
            - Can store any reasonable amount of data 

        - Cons 
            - Data is not easily accessible as a request to the backend is required 
            - Requires a backend to be developed 
            - May incur storage costs 

5. Rationale - We selected the local storage API as it provides a high level of cross platform support, offers a simple API for local data storage and retrieval, can store large amounts of data, and offers lower latency than other explored options. 
  

## Which programming language should we use?

1. Summary - In order to write an app that is compatible with a variety of platforms and can support multiple developers, we decided to use TypeScript as our app programing language. 
2. Problem - In order to develop an app that can be made available as a web page, a mobile app, and a desktop application, we need to select a programming language that is suitable to a variety of execution environments. Rather than writing the app multiple times for each platform, we would like to select a single language that can be used to build the app for all device types. 
3. Constraints - There are some technical constraints regarding language selection as the app should be compatible with a variety of devices. The selected language should be compatible with most browsers and should be compatible with both iOS and Android. The selected language should also be free and have a reasonably active community and sufficient framework options. 
4. Options -  
    1. JavaScript 
        - Pros 
            - Does not require transpilation 

        - Cons 
            - Only supports limited static type checking 
            - Code must be written with browser compatibility in mind 

    2. ClojureScript 
        - Pros 
            - The compiler takes care of most browser compatibility concerns 

        - Cons 
            - Would require that the team members learn Clojure 
            - Requires transpilation to JavaScript 

    3. TypeScript 
        - Pros 
            - Supports extensive static type checking 
            - The compiler takes care of most browser compatibility concerns 

        - Cons 
            - Requires transpilation to JavaScript 

5. Rationale - We chose TypeScript as the language for this project as it offers the cross platform compatibility of JavaScript in addition to features such as static type checking and automatic browser compatibility optimizations. We felt that static type checking is important for both inline code documentation and error correction when developing as a group. 
  

## Which web framework should we use?

1. Summary - In order to provide structure to the project codebase, we decided to use React as our web and mobile framework. 
2. Problem - In order to keep the app organized during development and to ensure that the app will function properly across a range of devices, we would like to use  a web framework that also supports mobile platforms. This framework should help to organize app components and to manage the app’s state. The framework should allow for the creation and use of composable components and for DOM change resolution when component state is updated. 
3. Constraints - The chosen framework should be relatively well supported and should be compatible with desktop, mobile, and web deployments. The chosen framework should also be compatible with TypeScript and should not require a subscription or payment. 
4. Options -  
    1. React 
        - Pros 
            - Widely used and supported 
            - Provides direct mobile support through React Native 
            - Compatible with TypeScript 

        - Cons 
            - Less lightweight than some of the other available options 

    2. Vue 
        - Pros 
            - More lightweight than the other listed options 
            - Compatible with TypeScript 

        - Cons 
            - Would require that team members learn a new framework 
            - Holds less of a market share than other frameworks 

    3. Angular 
        - Pros 
            - Created for use with TypeScript 

        - Cons 
            - Would require that team members learn a new framework 
            - Less performant than other options 

5. Rationale - We decided to use React as our framework for this project due to its high level of community support, ability to directly integrate with mobile platforms, and compatibility with TypeScript. This framework poses the lowest barrier to entry for the team as some team members have used it in the past to create websites and mobile apps. 
  

## What hosting service should we use?

1. Summary - In order for the SNapp web app to be accessible from the internet, we decided to use GitHub pages for static content hosting. 
2. Problem - In order for the SNapp web app to be accessible over the internet, we need to use a hosting provider to make the app’s static web resources available to internet enabled browsers. Without a hosting provider, users would not be able to directly access SNapp in a browser. 
3. Constraints - The client would like to select a low cost option for hosting and would not like to use UNC specific technologies such as Carolina Web Apps. The selected hosting provider must support static resource hosting but does not need to support server side scripting technologies such as Node.js or PHP. The selected option should also allow for the use of custom domain names. 
4. Options -  
    1. GitHub Pages 
        - Pros 
            - Free hosting option 
            - Can meet high levels of user demand 

        - Cons 
            - Does not offer server side scripting 

    2. GoDaddy 
        - Pros 
            - Offers basic server side scripting such as PHP 

        - Cons 
            - Available server side scripting options are limited (minimal Node.js support) 
            - Highest cost hosting option of those listed 
            - Does not scale to meet demand 
            - Does not offer as many cloud services as AWS 

    3. AWS 
        - Pros 
            - Not as expensive as GoDaddy hosting 
            - Can scale to meet demand 
            - Offers a variety of cloud services 

        - Cons 
            - Would incur a monthly cost after one year of free hosting 

5. Rationale - We decided to use GitHub Pages for hosting as this option is free and meets our minimum static resource hosting requirements. AWS is a more flexible hosting option although the use of AWS would add complexity to the project and would incur additional costs. As we do not require these additional services, we decided to use the service that was easiest to use and is most cost effective. 
  

## What tool should we use to draw WYSIWYP?

1. Summary - In order to render WYSIWYP notation to users, we decided to use SVGs for drawing in the browser. 
2. Problem - WYSIWYP notation must be printed to the browser DOM through a flexible rendering mechanism. This may involve the generation of an image that is inserted into the DOM or the generation of DOM nodes for each element drawn within the WYSIWYP output. 
3. Constraints - The chosen drawing technology should be compatible with React Native and should be supported by most browsers. The chosen rendering mechanism should not require the inclusion of any paid or proprietary libraries into our project. The selected rendering technology should also support all elements required for WYSIWYP notation including text, shapes, lines, transparency, animation, and user interaction.  
4. Options -  
    1. HTML5 Canvas 
        - Pros 
            - Supported by around 97% of browsers in use today 

        - Cons 
            - Generated WYSIWYP has a limited resolution 
            - Not well supported by React Native 
            - Animations may require complete canvas re-renders 
            - Does not automatically detect user interaction on a per element basis 

    2. SVG 
        - Pros 
            - Supported by around 90% of browsers in use today 
            - Support is present for React Native 
            - Generated WYSIWYP is scalable with high resolution 
            - Animations can be accomplished without re-rendering the entire SVG 
            - Automatically detects user interaction on a per element basis 

        - Cons 
            - Some browsers may render SVG nodes differently 

Rationale - We decided to use SVGs for WYSIWYP rendering due to their support by most browsers, ability to animate elements without re-rendering the entire SVG, their support on React Native, and their ability to detect user interactions with elements. Canvas was not selected as it is not able to fully support animations and would require that we develop a mechanism to detect user interactions with WYSIWYP elements. SVG also offers the flexibility of a DOM where elements can persist after creation and do not need to be redrawn when the output is rendered.