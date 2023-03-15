## Create Project

   ```bash
   npx create-vite-app [PROJECT-NAME] --template vue
   ```

## Setup Project structure

   - Create `views` directory in `src`
   - Create `HomeView.vue` file in `views` directory

     ```vue
     <template>
       <h1>HomePage</h1>
     </template>
     ```

   - Create `router` directory in `src`
   - Create `index.js` file in `router` directory

     ```js
     import { createRouter, createWebHistory } from "vue-router";

     //Pages imports
     import HomeView from "../views/HomeView.vue";

     const router = createRouter({
       history: createWebHistory(import.meta.env.BASE_URL),
       routes: [
         {
           path: "/",
           name: "home",
           component: () => HomeView,
         },
       ],
     });

     export default router;
     ```

   - in `main.js` add router to app

     ```ts
     import { createApp } from "vue";
     import "./style.css";
     import App from "./App.vue";
     import router from "./router";

     createApp(App).use(router).mount("#app");
     ```

   - in `App.js` make it simple

     ```vue
     <template>
       <RouterView />
     </template>
     ```
