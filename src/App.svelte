<script>
import Router from "svelte-spa-router";
import LoadingAnimation from "./lib/LoadingAnimation.svelte";
import PreviewPage from "./lib/PreviewPage.svelte";
// import Loading from "./lib/RectLoader.svelte";
import LoginEmailPage from "./lib/LoginEmailPage.svelte";

const routes = {
  "/": PreviewPage,
  "/login": LoginEmailPage,
};
</script>

<Router {routes} />
