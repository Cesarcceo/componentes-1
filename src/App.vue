<script setup>
  import ButtonCounter from './components/ButtonCounter.vue';
  import BlogPost from './components/BlogPost.vue';
</script>

<template>
  <h1>{{message}}</h1>
  <ButtonCounter />
  <BlogPost title="'Post 1'" id="1" body="1" colorText="primary"/>
  <BlogPost title="'Post 2'" id="2" body="2" colorText="secondary"/>
  <BlogPost title="'Post 3'" id="3" body="3" colorText="success"/>
</template>