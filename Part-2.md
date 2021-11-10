- Know what is a component
- Be able to create a new component
- Be able to create an array variable
- Know how to display variables in a table format
- Know what is Bootstrap
- Be able to add Bootstrap
- Be able to create a Bootstrap navbar, navbar-brand, navbar-nav and form within navbar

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

# Array variable

Edit file /src/components/Products.vue and in `<script>` add to default the data() ;

    data (){
        return {
          message: 'My Products',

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
        }
      },

# Display array in a table

Edit file /src/components/Products.vue and in `<template>` add after the `<h1>`;

    <table border=1>
      <thead>
        <tr>
          <th>Name</th>
          <th>Description</th>
          <th>Cost</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="product in products" :key="product.id">
          <td>{{ product.name }}</td>
          <td>{{ product.description }}</td>
          <td>{{ product.cost }}</td>
        </tr>
        </tbody>

    </table>

Run the result 

# Bootstrap

## Install Bootstrap support

    npm install --save @popperjs/core bootstrap

Edit the file src/main.js to import the installed bootstrap.

    import "bootstrap";
    import "bootstrap/dist/css/bootstrap.min.css";

## Apply Bootstrap

Edit file /src/components/Products.vue and replace `<table>` with;

    <div class="row">
        <table class="table" border=1>
        <thead >
            <tr class="table-primary">
            <th scope="col">Name</th>
            <th scope="col">Description</th>
            <th scope="col">Cost</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="product in products" :key="product.id">
            <td>{{ product.name }}</td>
            <td>{{ product.description }}</td>
            <td>{{ product.cost }}</td>
            </tr>
            </tbody>

        </table>
    </div>

Run the result.

# Create a Navigation bar

Lets use the example code from [Bootstrap 5](https://getbootstrap.com/docs/5.0/components/navbar/). 

## Create Navigation component

Create a new file src/components/Navigation.vue and place its contents there.

## Add Navigation bar to the view

Edit /src/App.vue and replace the `<template>` contents.

    <div class="container">
      <NavbarRow />  
      <Home title="Welcome"/>
      <Products title="My Products" />
    </div>

In `<script>`, add

    import NavbarRow from './components/Navigation'

And update the component list

    components: {
      Home, Products, NavbarRow
    }

Run the result.
