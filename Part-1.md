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

# Section 1

Create the folder views under /src. This is where we place our custom views.

Lets create the view for our Homepage. Create a file Home.vue and place these contents;

    <template>
      <div class="home"></div>
    </template>
    <script>
      export default {
        name: 'home',
        components: {},
      };
    </script>
