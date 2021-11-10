Vue 3 installation includes the following frameworks;

- Babel
- Eslint

# Create Vue project

## Installation

    npm install -g @vue/cli
    
    vue --version
    @vue/cli 4.5.15
    
    vue create helloworld

Select Vue 3, using arrow keys, then press Enter. This will start the installation process by downloading the required files.

    cd helloworld

Test the empty project

    npm run serve

Open a web browser and apply the provided URL.

# Creating Homepage View

Create the folder views/Home under /src. This is where we place our custom view for our Homepage.

Lets create the view for our Homepage. Create a file /src/Home/index.vue and place these contents;

    <template>
      <div class="home"><h1>{{title}}</h1>
        {{message}}
      </div>
    </template>
    <script>
      export default {
        name: 'home',
        components: {},
        props: {
            title: String
        },
        data(){
            return {
            message: 'Hello World!'
            }
        },
        methods: {
            alertMessage(){
            alert(this.message)
            }
        }
      };
    </script>

App.vue is the root component for our application. Edit /src/App.vue and replace contents of `<template>` and `<script>` with the following;

    <template>  
      <Home title="Welcome"/>
    </template>
    
    <script>
    import Home from './views/Home.vue'

    export default {
      name: 'App',
      components: {
        Home
      }
    }
    </script>

Test the application page.
