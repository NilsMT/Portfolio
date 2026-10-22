<template>
    <div id="realisation">
        <Header>
            <router-link
                class="btn btn-normal"
                to="/#realisations"
                title="Retour à l'accueil"
            >
                <span class="material-symbols-outlined" aria-hidden="true">
                    home
                </span>
            </router-link>

            <a
                href="#à-propos"
                title="Aller à la section À propos du projet"
                target="_self"
                class="btn btn-normal"
            >
                À propos du projet
            </a>
            <a
                href="#visuels"
                title="Aller à la section Quelques visuels"
                target="_self"
                class="btn btn-normal"
            >
                Quelques visuels
            </a>
        </Header>

        <section id="à-propos">
            <TitreSection titre="À propos du projet" />

            <h2>Qu'est-ce que c'est ?</h2>

            <p>
                La Chasse Au Trésor est un site web que j'ai créé pour une
                animation organisée pour un serveur communautaire sur
                Discord.<br />
                <a
                    target="_blank"
                    title="Nouvel onglet - Chasse au trésor 2024"
                    class="btn btn-secondary"
                    href="https://chasse-au-tresor-2024.vercel.app/"
                >
                    Lien vers le site web
                    <span class="material-symbols-outlined" aria-hidden="true">
                        open_in_new
                    </span>
                </a>
            </p>

            <h2>Pourquoi l'ai-je fait ?</h2>

            <p>
                Je l'ai fait car je voulais expérimenter la cryptographie et en
                même temps organiser la chasse au trésor annuelle du serveur
                discord dont je suis animateur.<br />
            </p>

            <h2>Comment l'ai-je réalisé ?</h2>

            <p>
                J'ai utilisé le framework Vue.js (Vue 3) et j'ai hébergé le site
                avec Vercel.<br />
                Pour la cryptographie j'ai écrit un processus de chiffrement et
                de déchiffrement en JavaScript qui intègre la
                <a
                    target="_blank"
                    title="Nouvel onglet - Wikipédia | Chiffre de Vigenère"
                    href="https://fr.wikipedia.org/wiki/Chiffre_de_Vigen%C3%A8re#La_table_de_Vigen%C3%A8re"
                >
                    table de Vinegère
                </a>
                .
            </p>
        </section>

        <section id="visuels">
            <TitreSection titre="Quelques visuels" />

            <div id="cont">
                <Img
                    imgName="ChasseAuTresor/site.png"
                    desc="Page d'accueil du site"
                />

                <Img
                    imgName="ChasseAuTresor/admindecryptcode.png"
                    desc="Page permettant de décoder les codes que les participants m'ont envoyé, afin de savoir qui a terminé la chasse au trésor"
                />
            </div>
        </section>

        <section id="accueil">
            <router-link class="btn btn-primary" to="/#realisations">
                Retour à l'accueil
                <span class="material-symbols-outlined" aria-hidden="true">
                    home
                </span>
            </router-link>
        </section>

        <Footer></Footer>
    </div>
</template>

<style>
#accueil {
    display: flex;
    justify-content: center;
    padding-top: var(--padding);
}

#realisation {
    gap: 2rem;
    display: flex;
    flex-direction: column;
}

#cont {
    display: flex;
    flex-direction: column;
    gap: var(--gap);
}

img {
    width: 100%;
    object-fit: contain;
    border-radius: var(--radius);
}

a:not(.btn) {
    color: var(--secondary);
}

a:not(.btn):hover {
    text-decoration: underline;
}

#res {
    line-height: 1.5;

    background-color: var(--bg-light);
    padding: var(--padding);
    border-radius: var(--radius);
}
</style>

<script>
import { useRealisationHead } from "../../composables/useRealisationhead";
import { RouterLink } from "vue-router";

import Header from "../../components/Header.vue";
import Footer from "../../components/Footer.vue";
import TitreSection from "../../components/TitreSection.vue";

import Img from "../../components/Img.vue";

export default {
    components: {
        RouterLink,
        Header,
        Footer,
        TitreSection,
        Img,
    },

    setup() {
        useRealisationHead();
    },
};
</script>
