<script setup>
  import ButtonCounter from './components/ButtonCounter.vue';
  import BlogPost from './components/BlogPost.vue';
  import { ref } from 'vue';

  const post = ref([
    {title: 'Post 1', id: '1', body: 'Contenido del post 1', colorText: 'primary'},
    {title: 'Post 2', id: '2', body: 'Contenido del post 2', colorText: 'secondary'},
    {title: 'Post 3', id: '3', body: 'Contenido del post 3', colorText: 'success'},
    {title: 'Post 4', id: '4', colorText: 'success'},
  ])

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