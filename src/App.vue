<script setup>
  import PaginatePost from './components/PaginatePost.vue';
  import BlogPost from './components/BlogPost.vue';
  import { ref } from 'vue';

  const posts = ref([])
  const postXPage = 10
  const inicio = ref(0)
  const fin = ref(postXPage)

  fetch('https://jsonplaceholder.typicode.com/posts')
      .then(response => response.json())
      .then(data => posts.value = data)


  const favorito = ref('')

  const camibarfav = (title) => {
    favorito.value = title;
  }

  const next = () => {
    inicio.value += postXPage;
    fin.value += postXPage;
  }

  const preview = () => {
    inicio.value -= postXPage;
    fin.value -= postXPage;
  }

</script>

<template>
  <div class="container">
    <h2>Mi Post Favorito: {{favorito}}</h2>
    <PaginatePost
      :inicio=inicio
      :fin=fin
      :posts-lenght=posts.length
      @next="next"
      @preview="preview"
    />
    <BlogPost
      v-for="post in posts.slice(inicio, fin)"
      :key="post.id"
      :title="post.title"
      :id="post.id"
      :body="post.body"
      @cambiarfavorito="camibarfav"
      class="mb-2"
    ></BlogPost>
  </div>
</template>