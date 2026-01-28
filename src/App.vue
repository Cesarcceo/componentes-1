<!-- <script>
import { ref } from 'vue';

export default {
  setup() {

    const counter = ref(0);
    
    return {
      counter
    }
  }
}

</script> -->

<script>
  export default {
    data() {
      return {
        message: 'Hello Vue 3!',
        counter: 0
      }
    },
    methods: {
      increment(){
        this.counter += 1;
      }
    }
  }
</script>

<template>
  <h1>{{message}}</h1>
  <button @click="increment">{{ counter }}</button>
</template>