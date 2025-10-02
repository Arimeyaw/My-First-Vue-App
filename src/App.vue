<template>
  <h1>{{ title }}</h1>
    <p>Welcome....</p>

  <div v-if="showModal">
    <Modal theme="sale" @close="toggleModal">
      <template v-slot:links>
        <a href="#">Sign up</a>
        <a href="#">More info</a>
      </template>
      <h1>SAAKS INGCO Giveaway!</h1>
      <p>Grab your INGCO drill for half the price!</p>
    </Modal>
  </div>

  <div v-if="showModal2">
    <modal theme="dark" @close="toggleModal2">
      <h1>SAAKS Company Limited</h1>
      <p>Welcome</p>
    </modal>
  </div>
  <button @click="toggleModal">open modal</button>
  <button @click="toggleModal2">open modal 2</button>
</template>

<script>
import Modal from "./components/Modal.vue";

export default {
  name: "App",
  components: { Modal },
  data() {
    return {
      title: "My First Vue App",
      header: "Sign up for the Giveaway!",
      text: "Grab your INGCO drill for half the price!",
      showModal: false,
      showModal2: false,
    };
  },
  methods: {
    toggleModal() {
      this.showModal = !this.showModal;
    },
    toggleModal2(){
      this.showModal2 = !this.showModal2
    }
  },

  //  methods:{
  //   handleClick(){
  //     console.log(this.$refs.name.classList.add('active'))
  //     this.$refs.name.focus()
  //   }
  //  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
h1 {
  border-bottom: 1px solid #ddd;
  display: inline-block;
  padding-bottom: 10px;
}
button{
  margin: 10px;
  padding: 10px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
}
button:hover{
  background: orange;
  color: white;
}
</style>
