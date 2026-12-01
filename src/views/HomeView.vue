<template>
<div>
    <header>
    <h1>Fire Burgers</h1>
  </header>
  <main>
    <section class="box">        
        <h2>Våra hamburgare</h2>
        <p>Vi har burgare för alla!</p>
        <div class="burger-list">
            <Burger v-for="burger in burgers"
                v-bind:burger="burger" 
                v-bind:key="burger.name"
                v-on:orderedBurger="addToOrder($event)"/>
        </div>
    </section>
    <section class="box">
        <h2>Leveransinformation</h2>
            <p>Vänligen fyll i dina uppgifter nedan:</p>
            <form>
                <p>
                    <label for="förnamn">Förnamn</label><br>
                    <input type="text" id="förnamn" v-model="fn" required="required" placeholder="Förnamn">
                </p>
                <p>
                    <label for="efternamn">Efternamn</label><br>
                    <input type="text" id="efternamn" v-model="ln" placeholder="Efternamn">
                </p>
                <p>
                    <label for="email">E-mail</label><br>
                    <input type="email" id="email" v-model="em" required="required" placeholder="E-mailaddress">
                </p>
            </form>
        <textarea rows="4" cols="50" placeholder="Övrig information" maxlength="100" v-model="otherInfo"></textarea>

        <h3>Könstillhörighet</h3>
        <p>Vänligen välj identifierad könstillhörighet:</p>
        <input type="radio" id="male" v-model="gender" value="male">
        <label for="male">Man</label><br>
        <input type="radio" id="female" v-model="gender" value="female">
        <label for="female">Kvinna</label><br>
        <input type="radio" id="other" v-model="gender" value="other">
        <label for="other">Annat</label><br>
        <input type="radio" id="undisclosed" v-model="gender" value="do not wish to provide" checked="checked">
        <label for="undisclosed">Vill ej ange</label><br>

        <h3>Betalningsmetod</h3>
            <p>Vänligen välj din betalningsmetod:</p>
            <p>
                <label for="mottagare">Mottagare</label><br>
                <select id="mottagare" v-model="rcp">
                    <option>Enkronor</option>
                    <option selected="selected">MousePay</option>
                    <option>Guldmynt</option>
                    <option>Godis</option>
                </select>
            </p>
  
    <h3>Adress för leverans</h3>
            <p>Vänligen välj önskad leveransplats på kartan:</p>
    <div class="map-wrapper">
        <div id="map" v-on:click="setLocation">
            <div id="dots">
                <div v-bind:style="{ left: location.x + 'px', top: location.y + 'px'}">
                T
                </div>
            </div>
        </div>
    </div>
    </section>
    <section id="submit button">
        <button type="submit" v-on:click="sendOrder">
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRwv0RkTfE89cb0243Uvhe2UGknFF6d_jGcPvZWIhZkgQ&s=10" style="width: 25px"> 
        Skicka beställning
        </button>
    </section>
  </main>
  <footer>
    &copy; 2026 Klaras hamburgershop
  </footer> 
</div>    
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");
function MenuItem(name, kCal, URL_image, gluten, lactose) {
  this.name = name;
  this.URL_image = URL_image;
  this.kCal = kCal;
  this.gluten = gluten;
  this.lactose = lactose;
}

let Burgers = [
  new MenuItem(
    "Monster Truck Burger",
    782,
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTNpLGAUsxmNY8bgaTeA1z4bvQX8SPD9H2WTdB5wP9TEw&s=10",
    true,
    true
  ),

  new MenuItem(
    "Cheeseburger Maximum",
    7200,
    "https://brams.se/img/hitta-brams.webp",
    true,
    true
  ),

  new MenuItem(
    "Sweet Home Fries",
    8,
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQu_yI7rwoa-Mr_bB7MRNaaBZXFYpd856V6iG9jlEokaw&s=10",
    false,
    false
  )
];
console.log(Burgers);

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
        burgers: menu,
      fn: "",
      ln: "",
      em: "",
      otherInfo: "",
      gender: "do not wish to provide",
      rcp: "MousePay",
      orderedBurgers: {},
        location: { x: 0,
                y: 0}
    }
},
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
      };
    },
    addToOrder: function (event) {
        this.orderedBurgers[event.name] = event.amount;
        console.log(this.orderedBurgers)
    },
    sendOrder: function () {
      console.log({
        fn: this.fn,
        ln: this.ln,
        em: this.em,
        otherInfo: this.otherInfo,
        gender: this.gender,
        rcp: this.rcp
      });
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: {
            x: this.location.x,
            y: this.location.y,
            fn: this.fn,
            ln: this.ln,
            em: this.em,
            otherInfo: this.otherInfo,
            gender: this.gender,
            rcp: this.rcp
        },
        orderItems: this.orderedBurgers
      });
  },
    setLocation: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };
      this.location = {
        x: event.clientX - 10 - offset.x,
        y: event.clientY - 10 - offset.y
      };
    },
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@400;500;600;700&display=swap');

body {
    font-family: 'DM Sans', sans-serif;
    font-size: 12pt;
}

h1, h2, h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-weight: 400;
    letter-spacing: 1px;
    color: yellow;
}

h1 {
    font-size: 36pt;
}

button, input, select, textarea {
    font-family: inherit;
}

main, header, footer {
    max-width: 40rem;
    margin: 0 auto;
}

main {
    background-color: darkgreen;
    color: yellow;
}

header {
    background-image: url(https://azdelonboard.com/wp-content/uploads/2021/02/Fire-Header.jpg);
    background-size: cover;
    overflow: hidden;
    width: 100%;
    height: 200px;
}

header h1 {
    margin: 0 auto;
    text-align: center;
    color: white;
}

.box {
    padding: 1em;
}

.burger-list {
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
}

.map-wrapper {
  width: 100%;
  max-width: 40rem;
  height: 400px;
  overflow: scroll;
}
  #map {
    position: relative;
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
  }

  #dots div {
  position: absolute;
  background: black;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
}
</style>