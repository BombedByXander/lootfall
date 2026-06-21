<script lang="ts">
    import { onMount } from "svelte";

    import "$lib/css/editor.css";

    onMount(() => {
        import("$lib/components/building-editor/main.ts");
    });
</script>

<div id="editor-ui"></div>
<!-- svelte-ignore a11y_positive_tabindex -->
<canvas id="cvs" tabindex="1"></canvas>
<div id="game-touch-area"></div>
