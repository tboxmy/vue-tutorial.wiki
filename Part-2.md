Know what is a component
Be able to create a new component
Be able to create an array variable
Know how to display variables in a table format
Know what is Bootstrap
Be able to add Bootstrap
Be able to create a Bootstrap navbar, navbar-brand, navbar-nav and form within navbar

# Creating components

We will use the style of Single File Component.

Create the file /src/components/Products.vue and add the codes;

    <template>
      <div class="products">
          <h1>{{ title }}</h1>
      </div>
    </template>
    <script>
    export default {
      name: 'Products',

      props: {
        title: String
      }
    }
    </script>

Edit /src/App.vue

After the `<Home />`, add `<Products title="My Products" />`.

After `import Home `, add `import Products from './components/Products'`

Add the Products to the components.

    components: {
        Home, Products
      }

