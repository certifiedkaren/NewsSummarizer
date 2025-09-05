<template>
  <nav class="text-white px-6 py-4 flex justify-between items-center border-b border-gray-700">
    <router-link to="/" class="text-xl font-bold">MyApp</router-link>

    <ul class="flex space-x-6">
      <li><router-link to="/" class="hover:text-gray-300">Home</router-link></li>
      <li><router-link to="/about" class="hover:text-gray-300">About</router-link></li>
      <li><router-link to="/contact" class="hover:text-gray-300">Contact</router-link></li>
    </ul>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
}
</script>
