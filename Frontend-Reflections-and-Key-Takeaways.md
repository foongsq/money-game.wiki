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
