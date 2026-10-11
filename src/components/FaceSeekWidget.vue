<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from "vue";

const WIDGETS = {
  face: { src: "https://www.faceseek.online/widget.js", url: "https://www.faceseek.online/face-search", text: "free reverse face search" },
  ai: { src: "https://www.faceseek.online/ai-widget.js", url: "https://www.faceseek.online/ai-image-detector", text: "free AI & deepfake detector" },
};

const props = defineProps({
  kind: { type: String, default: "face" },
  refCode: { type: String, default: "YOURCODE" },
});

const box = ref(null);

function mount() {
  const w = WIDGETS[props.kind];
  if (!box.value || !w) return;
  box.value.innerHTML = "";
  const s = document.createElement("script");
  s.src = w.src;
  s.async = true;
  s.dataset.ref = props.refCode;
  box.value.appendChild(s);
}

onMounted(mount);
watch(() => [props.kind, props.refCode], mount);
onBeforeUnmount(() => {
  if (box.value) box.value.innerHTML = "";
});
</script>

<template>
  <div>
    <div ref="box"></div>
    <p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">
      Powered by <a :href="WIDGETS[kind].url" target="_blank" rel="noopener">FaceSeek</a> &mdash; {{ WIDGETS[kind].text }}
    </p>
  </div>
</template>
