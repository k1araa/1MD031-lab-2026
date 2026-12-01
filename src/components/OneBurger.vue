<template>
  <div class="burger">
    <h3>{{ burger.name }}</h3>
    <img v-bind:src="burger.URL_image"
        v-bind:alt="burger.name" v-bind:title="burger.name">
    <p>{{ burger.kCal }} kcal</p>
    <ul>
      <li v-if="burger.lactose">Innehåller laktos</li>
      <li v-if="burger.gluten">Innehåller gluten</li>
    </ul>
    <button type="button" v-on:click="decreaseAmount">
      -
    </button>
    <button type="button" v-on:click="increaseAmount">
      +
    </button>
    {{ amountOrdered }}
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0,
    }
  },
  methods: {
    increaseAmount: function (event) {
      this.amountOrdered++
      this.$emit('orderedBurger', { name:   this.burger.name, 
                                amount: this.amountOrdered 
                              }
      );
    console.log(this.amountOrdered)
    },
    decreaseAmount: function (event) {
      if (this.amountOrdered > 0) { 
        this.amountOrdered-- }
        this.$emit('orderedBurger', { name:   this.burger.name, 
                                amount: this.amountOrdered 
                              }
      );
        console.log(this.amountOrdered)
    }
  }
}

</script>


<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.burger {
    width: 190px;
}

.burger img {
    width: 190px;
    height: 190px;
    object-fit: cover;
    display: block;
}
.burger ul { min-height: 3em; }

</style>