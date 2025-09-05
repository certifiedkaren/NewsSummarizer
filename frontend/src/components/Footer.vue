<template>
  <footer class="text-white text-center py-6 mt-8">
    <p>&copy; 2025 MyApp. All rights reserved.</p>
    <div class="flex justify-center space-x-4 mt-2">
      <router-link to="/privacy" class="hover:text-gray-300">Privacy Policy</router-link>
      <router-link to="/terms" class="hover:text-gray-300">Terms of Service</router-link>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer',
}
</script>
