<script setup>
import { onMounted } from 'vue';
import { withBase } from 'vitepress';

const destinations = {
  "registration-and-creation": "chat-message.html#register-and-create-the-component",
  "choosing-the-host": "index.html",
  "frontend": "chat-message.html#frontend",
  "interaction-contract": "chat-message.html#interaction-contract",
  "persistence-and-boundaries": "chat-message.html#persistence-and-boundaries",
  "workbench-and-launcher-views": "workbench.html",
  "fill-or-send-a-chat-message-from-a-resident-view": "workbench.html#fill-or-send-a-chat-message-from-a-resident-view",
  "local-preference-storage": "workbench.html#local-preference-storage"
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
- [Workbench page](en-dev-star-guides-plugin-views-workbench)
- [Shared Bridge API](en-dev-star-guides-plugin-views-bridge)
- [Backend Web APIs](en-dev-star-guides-plugin-views-web-api)
