# Objectives

- Know how to use vue-router to route URL
- Create a login form
- Know how to add route in navigation bar
- Know how to add fontawesome icons

# Pre-requisites

Completed part 1 and part 2 (refer to [tutorial](https://tboxmy.blogspot.com/2021/11/building-vue-single-page-application.html) )

# Vue-router

Routers provide URL configurations for our application. E.g. a user through a web browser can be directed to /login, /products, /product/210, /product/210/edit or /home. 

In Vue the package vue-router must installed. Then the file router.js or a folder can be used to configure where each url is to perform its operation.

## Installation

``
npm install --save vue-router@4
``
Create the file /src/router/index.js. If the folder doesn't exist, create one. Add the following content

    import { createWebHistory, createRouter } from "vue-router";
    import Products from "@/components/Products.vue";
    
    const routes = [
      {
        path: "/",
        alias: "/products",
        name: "Products",
        component: Products,
      },
      {
        path: "/login",
        name: "Login",
        component: Login,
        props: true,
      },
    ];
    
    const router = createRouter({
      history: createWebHistory(),
      routes,
    });
    
    export default router;



Edit/add src/main.js 

    import router from "./router";

    createApp(App)
      .use(router)
      .mount("#app");

Edit src/App.vue. Remove mention of Products, then replace <template> with following

    <template>
     <div id="app">
        <NavbarRow />      
        <div class="container mt-3">
        <div class="row">
           <router-view />
        </div>
        </div>  
      </div>  
    </template>

Run the application and notice the default route is to the alias /products




