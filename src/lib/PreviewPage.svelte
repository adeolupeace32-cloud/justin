<script>

import previewlogo from '../assets/previewlogo.png';
import { push } from 'svelte-spa-router';
let lang = 'EN';
let frlang = 'FR';
let previewContent = {
     EN: {
      title: 'Do it Faster with the MyBell app',
      paragraph: 'The app makes it simpler and faster to manage your bills and services.',
      link: 'Learn more',
      btntext: 'Continue in app',
      footerheader: 'Or, use our mobile website',
      footerlink: 'Continue on bell.ca',
      toggle: 'FR',
    },
    FR:  {
    "title": "Faites-le plus rapidement avec l’application MyBell",
    "paragraph": "L’application simplifie et accélère la gestion de vos factures et services.",
    "link": "En savoir plus",
    "btntext": "Continuer dans l’application",
    "footerheader": "Ou utilisez notre site mobile",
    "footerlink": "Continuer sur bell.ca",
    "toggle": "FR"
}

}

 function toggleLang() {
    lang = lang === 'EN' ? 'FR' : 'EN';
  }

function pushToPage() {
    push('/login')
}

</script>

<div class="main-content">
    <div class="topbar">
      <div class="topbar-logo"><img src={previewlogo} alt="Logo"/></div>
      <button class="lang-toggle" on:click={toggleLang}>{previewContent[lang].toggle}</button>
    </div>
    <div class="card">
    <div class="card-logo-background">
        <img src={previewlogo} class="card-logo" alt="logo"/>
    </div>
    <h2 class="card-title">{previewContent[lang].title}</h2>
    <p class="card-paragraph">{previewContent[lang].paragraph}</p>
    <a class="card-link" href="https://support.bell.ca/mobility/self_serve_options/bell-self-serve-app">{previewContent[lang].link}</a>
    <button class="card-button" on:click={pushToPage}>{previewContent[lang].btntext}</button>

    <div class="sep"></div>
    <h3 class="card-footer">{previewContent[lang].footerheader}</h3>
    <a class="card-footer-link" href="https://support.bell.ca/mobility/self_serve_options/bell-self-serve-app">{previewContent[lang].footerlink}</a>
</div>
    <div class="card fr-card">
    <div class="card-logo-background">
        <img src={previewlogo} class="card-logo" alt="logo"/>
    </div>
    <h2 class="card-title">{previewContent[frlang].title}</h2>
    <p class="card-paragraph">{previewContent[frlang].paragraph}</p>
    <a class="card-link" href="https://support.bell.ca/mobility/self_serve_options/bell-self-serve-app">{previewContent[frlang].link}</a>
    <button class="card-button" on:click={pushToPage}>{previewContent[frlang].btntext}</button>

    <div class="sep"></div>
    <h3 class="card-footer">{previewContent[frlang].footerheader}</h3>
    <a class="card-footer-link" href="https://support.bell.ca/mobility/self_serve_options/bell-self-serve-app">{previewContent[frlang].footerlink}</a>
</div>
</div>



 <style>

  .main-content {
    width: 100%;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    background: #D3D3D3;
  }

   .topbar {
      background: #1a5fa8;
      height: 72px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 40px;
      flex-shrink: 0;
    }


   .topbar-logo img {
      height: 40px;
      max-width: 160px;
      object-fit: contain;
      display: block;
    }


    .lang-toggle {
        color: white;
    }

    .card {
        color: black;
        background: white;
    }

    .card-logo-background {
        background: #1a5fa8;
        width: 80px;
        height: 80px;
        border-radius: 10px;
        padding: 5px;
        display: flex;
        justify-content: center;
        align-items: center;
        margin: 20px 25px;
    }

    .card-logo {
      height: 20px;
      object-fit: contain;
      display: block;
    }

    .card-title {
        margin: 20px 25px;
    }

    .card-paragraph {
        color: #3f4143;
        margin: 0 25px;
    }

    .card-link {
        display: block;
        margin: 0 25px;
        text-decoration: underline;
        cursor: pointer;
    }

    .card-button {
        margin: 20px 25px;
        background: #1a5fa8;
        color: white;
        border-radius: 2px;
        height: 30px;
        padding: 5px;
        border-top-left-radius: 4px;
        border-top-right-radius: 4px;
        border-bottom-left-radius: 4px;
        border-bottom-right-radius: 4px;
        display: flex;
        justify-content: center;
        align-items: center;
    }

    .sep {
        height: 2px;
        margin: 20px 0;
        background: #D3D3D3;
    }

    .card-footer {
        margin: 0 25px;
    }

    .card-footer-link {
        display: block;
        margin: 0 25px;
        text-decoration: underline;
        margin-bottom: 10px;
        cursor: pointer;

    }

    .fr-card {
        margin-top: 20px;
    }


   
 
  
</style>