<template>
    <div id="presentation">
        <TitreSection titre="Présentation" />
        <p>
            Bonjour, je m'appelle <strong>Nils Moreau--Thomas</strong> et j'ai
            {{ age }} ans.<br />
            Développeur passionné, je suis actuellement élève ingénieur à
            l'ESIEE Paris.<br />
            Originaire de la région nantaise, je m'intéresse particulièrement à
            la conception et au développement de logiciels, aux architectures
            logicielles, aux technologies web ainsi qu'aux évolutions
            technologiques dans le domaine de l'informatique.<br />
            J'apprécie les projets techniques stimulants qui me permettent
            d'apprendre, de développer mes compétences et de relever de nouveaux
            défis.
        </p>

        <a
            class="btn btn-secondary"
            target="_blank"
            :href="getCVFr()"
            title="Nouvel onglet - NMT | Fr_CV_Nils_Moreau--Thomas.pdf"
        >
            Voir Mon CV
            <span class="material-symbols-outlined" aria-hidden="true">
                description
            </span>
        </a>

        <!--NOTE: CV Belge -->
        <!-- <div id="alt_cv_links">
            <a
                target="_blank"
                :href="getCVBe()"
                hreflang="be"
                lang="be"
                title="Nouvel onglet - NMT | Be_CV_Nils_Moreau--Thomas.pdf"
            >
                Version Belge
            </a>
        </div> -->

        <div id="grid">
            <div>
                <h2>Mes forces</h2>
                <ul>
                    <li>Organisé</li>
                    <li>Créatif</li>
                    <li>Déterminé</li>
                    <li>Curieux</li>
                </ul>
            </div>

            <div>
                <h2>&</h2>
            </div>

            <div>
                <h2>mes faiblesses</h2>
                <ul>
                    <li>Impatient</li>
                    <li>Acharné</li>
                </ul>
            </div>
        </div>
    </div>
</template>

<style scoped>
#alt_cv_links {
    margin-top: var(--padding);
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: var(--gap);
}

#grid {
    display: grid;
    grid-template-columns: repeat(3, fit-content(100%));
    gap: var(--gap);
}

#grid > * > ul {
    line-height: 1.5;
    display: flex;
    flex-direction: column;
    justify-content: center;

    background-color: var(--bg-light);
    padding: var(--padding);
    padding-left: calc(var(--padding) * 2);
    border-radius: var(--radius);
}
</style>

<script>
import TitreSection from "../TitreSection.vue";
import { ref } from "vue";

const age = ref(0);

const birthDate = new Date("2004-10-12");
const today = new Date();

age.value = today.getFullYear() - birthDate.getFullYear();
const monthDifference = today.getMonth() - birthDate.getMonth();

if (
    monthDifference < 0 ||
    (monthDifference === 0 && today.getDate() < birthDate.getDate())
) {
    age.value--;
}

export default {
    name: "Presentation",
    components: {
        TitreSection,
    },
    setup() {
        return {
            age,
        };
    },
    methods: {
        getCVFr() {
            return new URL(
                `../../assets/docs/Fr_CV_Nils_Moreau--Thomas.pdf`,
                import.meta.url,
            ).href;
        },
        getCVBe() {
            return new URL(
                `../../assets/docs/Be_CV_Nils_Moreau--Thomas.pdf`,
                import.meta.url,
            ).href;
        },
    },
};
</script>
