Know what is a component
Be able to create a new component
Be able to create an array variable
Know how to display variables in a table format
Know what is Bootstrap
Be able to add Bootstrap
Be able to create a Bootstrap navbar, navbar-brand, navbar-nav and form within navbar

# Setting Development environment

Edit file /src/main.js and add;

    Vue.config.productionTip = false

# Creating components

This uses the style of Single File Component.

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

