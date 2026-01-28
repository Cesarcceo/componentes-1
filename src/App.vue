<script setup>
  import PaginatePost from './components/PaginatePost.vue';
  import BlogPost from './components/BlogPost.vue';
  import LoadingSpinner from './components/LoadingSpinner.vue';
  import { onMounted, ref } from 'vue';

  const posts = ref([])
  const postXPage = 10
  const inicio = ref(0)
  const fin = ref(postXPage)
  const loading = ref(true)

  // fetch('https://jsonplaceholder.typicode.com/posts')
  //     .then(response => response.json())
  //     .then(data => posts.value = data)
  //     .finally (() => {
  //       setTimeout(()=> loading.value= false, 2000)
  //     })

  onMounted (async() => {
    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/posts');
      posts.value = await response.json();
    } catch (error) {
      console.log(error);
    }finally{
      setTimeout(()=> loading.value = false, 2000);
    }
  })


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
  <LoadingSpinner v-if="loading"/>

  <div class="container" v-else>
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