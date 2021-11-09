# The router, login form and font awesome icons

## Objectives

- Know how to use vue-router to route URL
- Create a login form
- Know how to add route in navigation bar
- Know how to add fontawesome icons

## Pre-requisites

Completed part 1 and part 2 (refer to [tutorial](https://tboxmy.blogspot.com/2021/11/building-vue-single-page-application.html) ). Load Part 2 codes (its called tags in this tutorial) before proceeding.

# Vue-router

Routers provide URL configurations for our application. E.g. a user through a web browser can be directed to /login, /products, /product/210, /product/210/edit or /home. 

By default, it is possible to create a simple router for a small Vue application. The official [Vue Router](https://github.com/vuejs/vue-router-next) package is MIT licensed, which is open sourced and is installed as package named vue-router to provide wider number of router capabilities. Then the file router.js or a folder can be used to configure where each url is to perform its operation.

Each route default name is `default`, unless provided with a name. An example to declare a route with the name user.

    const routes = [
      {
        path: '/user/:username',
        name: 'user',
        component: User
      }
    ]

To link to this route

    <router-link :to="{ name: 'user', params: { username: 'tboxmy' }}">
      User
    </router-link>

## Steps to declare a route

In /src/router.js OR /src/router/index.js do the following 3 steps.

1. Import vue-router
`import { createRouter, createWebHistory } from 'vue-router'`

2. Import target component or view

        import News from './views/News.vue'
        import Body from './views/Body.vue'
        import Highlight from './views/Highlight.vue'

3. Declare the route and its name.

        export const router = createRouter({
          history: createWebHistory(),
          routes: [
            {
              path: '/',
              components: {
                default: News,
                second: Body,
                third: Highlight,
              },
            },
            {
              path: '/highlights',
              components: {
                default: Highlight,
                second: News,
              },
            },
          ],
        })

Alternatively, the routes can be declared as a constant and declared its use in the router. Example where routes are declared as a separate constant.

        const router = createRouter({
          history: createWebHistory(),
          routes,
        });

4. Use a router in the application. Edit /src/main.js

        import { router } from './router'

        createApp(App).use(router)
        .mount('#app')

5. Apply the route to a component OR to /src/App.js

        <template>
          <h1>Route Example</h1>
          <ul>
            <li>
              <router-link to="/">Home</router-link>
            </li>
            <li>
              <router-link to="/highlights">Highlights</router-link>
            </li>
          </ul>
          <router-view class="view one"></router-view>
          <router-view class="view two" name="second"></router-view>
          <router-view class="view three" name="third"></router-view>
        </template>

In the `<router-link to="/highlights">Highlights</router-link>` it means a hyperlink where the user will be send to location `highlights`. Navigation to a link without having a hyperlink can be done as `router.push({ name: 'second'})`.

Parameters can be sent along with the route 
` 
router.push({ name: 'second', params: {username: 'tboxmy'})
`

If username was declared as a variable or constant. Every params must be specified with a String or Number.

    const username = 'tboxmy
    
    router.push({ name: 'second', params: {username} })

Or using path instead of name 
`
router.push({ path: `/user/${username}` })
`

## Route history

A parameter is provided to indicate how many steps to go back Or forward in the web browser history stack. To go back 1 step `route.go(-1)`.

To go forward 1 step `route.go(1)` or to go forward 3 steps `route.go(3)`.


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

## Update Navigation bar

Here is an example of how router-link uses relative URL, instead of a route name. 

Let's clean up the navigation bar to have only link to the homepage and to /products. We will expand from here later. Edit /src/components/Navigation.vue and replace with following

    <template>
        <div class="row">
        <div class="NavbarPage hold-transition sidebar-mini layout-fixed">
            <nav class="navbar navbar-expand-lg navbar-light bg-light">
                <div class="container-fluid">
                    <router-link to="/" class="navbar-brand">HOME</router-link>
                    <div class="navbar-nav mr-auto">
                        <li class="nav-item">
                        <router-link to="/products" class="nav-link">Products</router-link>
                        </li>
                    </div>
                </div>
            </nav>
        </div>
        </div>
    </template>
    <script>

    </script>

Run the application and notice the clean navigation bar. Our Products table is now missing its contents.

## Load dummy data in Products component

The function data() return variables that is used in the vue template. In the example below, msg and content are string variables. The products is an array of 2 objects. Within the template, these variables can be access like this `{{content}}`.

At this point, the table for Products is empty. Lets create an array of data and pass its values into the table. Edit /src/components/Products.vue, and within the `<scripts>` delete prop and its contents. Replace it with the following

    data(){
      return {
        msg: "My products",
        content: "",
        products: [
          {
            id: 1,
            name: "Leather shield",
            description: "Tough leather",
            cost: 120 },
          { id:2,
            name: "Heavy Leather shield",
            description: "Double leather layers",
            cost: 150 },
        ],
      };
    },

Run the application and ensure dummy data is displayed.

# Exercise 1

Practise to create a new component, calling function within component, add layout of form fields, creating a route and applying a link with route.

1. Create a new component named Login.vue. This will contain a form to enter username, password and a button "Submit".
2. Add a route /login named as login.
3. Add a link to the right of the navigation bar with the text "Login". Where when clicked, it routes to /login.
4. In component Login.vue, when user clicks button "Submit", call the windows Alert function to display the username that was keyed in.

# Use Font Awesome icons

Font Awesome is a toolkit to provide standard fonts and icons based on CSS. The package Font Awesome Free is available for use as SIL Open Font License 1.1, Creative Commons Attribution 4.0 and MIT License. There is an alternative package that requires a fee for its use. 

Among the icons available are address card (fa-address-card), alias (fa-alias), bell (fa-bell), paper plane (fa-paper-plane), camera (fa-camera). The example code loads all of the icons.
- free-solid-svg-icons or fas, provide icons that are type solid which is striking.
- free-regular-svg-icons or far, provide icons of regular type.
There are also type light, and duotone.

Example, To load all icon of type regular, `import { far } from "@fortawesome/free-regular-svg-icons";`

To load only the camera icon, `import { faCamera } from "@fortawesome/free-regular-svg-icons";` 

fontawesome-svg-core provides the functionality, but not the icon itself.

[vue-fontawesome](https://www.npmjs.com/package/@fortawesome/vue-fontawesome#get-started) integrates with Vue the capability to use fontawesome icons. 

## Installation

Install the Font Awesome packages

    npm install @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/free-regular-svg-icons
    npm install @fortawesome/vue-fontawesome@prerelease

We can choose which packages to use within our application. For this example, we will load all of the above packages. Edit /src/main.js and add

    import { dom, library } from "@fortawesome/fontawesome-svg-core";
    import { FontAwesomeIcon } from "@fortawesome/vue-fontawesome";
    
    import { fas } from "@fortawesome/free-solid-svg-icons";
    library.add(fas);
    
    import { far } from "@fortawesome/free-regular-svg-icons";
    library.add(far);
    
    dom.watch();

## Display icons

In any template or view, the icons are displayed in the format `<i class="far fa-paper-plane"></i>`

Lets edit /src/components/Navigation.vue and replace the text 'Products' with an icon.

    <i class="far fa-address-card"></i>

Run the application and Open in a browser.

- To add notes and exercises.

