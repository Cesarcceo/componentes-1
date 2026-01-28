<script setup>
  import ButtonCounter from './components/ButtonCounter.vue';
  import BlogPost from './components/BlogPost.vue';
</script>

<template>
  <h1>{{message}}</h1>
  <ButtonCounter />
  <BlogPost :title="'Post 1'"/>
  <BlogPost :title="'Post 2'"/>
  <BlogPost :title="'Post 3'"/>
</template>