<script setup>
  import ButtonCounter from './components/ButtonCounter.vue';
  import BlogPost from './components/BlogPost.vue';
  import { ref } from 'vue';

  const post = ref([])

  fetch('https://jsonplaceholder.typicode.com/posts')
      .then(response => response.json())
      .then(data => post.value = data)


  const favorito = ref('')

  const camibarfav = (title) => {
    favorito.value = title;
  }
</script>

<template>
  <h1>{{message}}</h1>
  <h2>Mi Post Favorito: {{favorito}}</h2>
  <ButtonCounter />
  <BlogPost
    v-for="post in post"
    :key="post.id"
    :title="post.title"
    :id="post.id"
    :body="post.body"
    :colorText="post.colorText"
    @cambiarfavorito="camibarfav"
  ></BlogPost>
</template>