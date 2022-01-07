## Vue Ecosystem

![Vue Ecosystem](https://github.com/foongsq/money-game/blob/master/docs/images/vue_ecosystem.png)

## Concept: Caching for frontend

In my previous projects, I have come to realise that my websites have low performance (high latency) and I think that this is because I didn't do any caching on the frontend. Hence I want to do frontend caching for this project to increase performance.

Caching provides speedy navigation and greater control over what is stored by avoiding unnecessary requests to the backend. The purpose of caching is to reduce the number of interactions between frontend and backend. For example, when you need the list of store items in homepage and also in products page, we don't want to be fetching the list of store items every time the user navigates from the homepage to the products page, so we cache it, and only fetch or update the cache when we update the data fetched. For my money game, there is nowhere the user can navigate to, hence caching will not benefit us in this aspect.

## Design Decision: Whether to use Vuex

**(Theory)** I have seen cases where people put all their API calls inside the Vuex store, and dont do API calls anywhere else. [This stack overflow answer](https://stackoverflow.com/questions/57710800/when-should-i-use-vuex) says that the main purpose of using Vuex is to have a single source of truth for your data. Rather than allowing one particular component to update data directly, we delegate the updating of data to a separate module, the store. So any component using that data will be notified about the change. This helps to prevent cyclic update loops. But sometimes this pattern is overused because it doesnt make sense to keep data that is only used by one component in the store. Since no other component needs to know about any changes to the data, it should be managed in the component using it. Vuex is also great for enabling server side rendering.

**Pros:**
- Makes app easily extendible. Although it is unlikely that we will be extending on this app, we never know what could happen in the future, so I think that it is good to make the app as extendible as possible.
- Can learn how to use Vuex for future more complex projects.

**Cons:**
- Greater implementation costs
- Might seem redundant for this simple app

## Concept: Vuex

This diagram gives a good overview of how vuex works. This was taken from [vuex official documentation](https://vuex.vuejs.org/#what-is-a-state-management-pattern).
![Vuex Overview](https://github.com/foongsq/money-game/blob/master/docs/images/vuex_overview.png)

## Read up: Webpacks

According to [Wikipedia](https://en.wikipedia.org/wiki/Webpack), webpack is an open-source JavaScript module bundler. It is made primarily for JavaScript, but it can transform front-end assets such as HTML, CSS, and images if the corresponding loaders are included. webpack takes modules with dependencies and generates static assets representing those modules. Webpack takes the dependencies and generates a dependency graph allowing web developers to use a modular approach for their web application development purposes. It can be used from the command line, or can be configured using a configuration file which is named webpack.config.js. This file is used to define rules, plugins, etc., for a project. (webpack is highly extensible via rules which allow developers to write custom tasks that they want to perform when bundling files together.)

So I believe that webpacks are a way of managing dependencies?

At first, websites were small bundles of html,css and js files. But to make making websites easier, we introduces new libraries, frameworks and design patterns (like vue, react) to give developers a more powerful and simpler way of writing javascript applications. The drawback is the it creates large amounts of files which impacted storage and performance. So they started to provide mechanisms for splitting javascript programs up into separate modules that can be imported when needed. Some javascript libraries and frameworks that enable module usage is RequireJS, webpack, and babel. Modern browsers have also started to support module usage, by optimizing loading of modules, making it more efficient than having to use a library. (What's the difference between using a library and modules?)

## Read up: Code splitting

## Read up: Polyfills
