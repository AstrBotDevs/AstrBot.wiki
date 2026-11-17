<script setup>
import { onMounted } from 'vue';
import { withBase } from 'vitepress';

const destinations = {
  "registration-and-creation": "chat-message.html#register-and-create-the-component",
  "choosing-the-host": "index.html",
  "frontend": "chat-message.html#frontend",
  "interaction-contract": "chat-message.html#interaction-contract",
  "persistence-and-boundaries": "chat-message.html#persistence-and-boundaries",
};
onMounted(() => {
  const anchor = decodeURIComponent(window.location.hash.slice(1));
  window.location.replace(withBase("/en/dev/star/guides/plugin-views/" + (destinations[anchor] || "chat-message.html")));
});
</script>

# Documentation moved

The content is now organized under [Plugin views](en-dev-star-guides-plugin-views-index):

- [Standalone plugin page](en-dev-star-guides-plugin-views-plugin-page)
- [Interactive message component](en-dev-star-guides-plugin-views-chat-message)
- [Shared Bridge API](en-dev-star-guides-plugin-views-bridge)
- [Backend Web APIs](en-dev-star-guides-plugin-views-web-api)
