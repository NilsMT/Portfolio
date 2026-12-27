<template>
    <div id="avenir">
        <TitreSection titre="Avenir" />

        <h2>Quels métiers ?</h2>

        <div id="metiers" class="fake_p">
            J'envisage de travailler en tant que :
            <ul>
                <li>Ingénieur logiciel</li>

                <li>Développeur Web Full-Stack</li>
                <li>Développeur Web Front-End</li>
                <li>Développeur Web Back-End</li>
                <li>Développeur d'applications Web et mobiles</li>
            </ul>
        </div>

        <h2>Quelles entreprises ?</h2>

        <p>
            De la startup au grand groupe, en France ou à l'étranger, je n'ai
            aucune préférence.
        </p>

        <h2>Projet de vie</h2>

        <p>
            À l'avenir, je souhaite évoluer en tant qu'ingénieur logiciel ou
            développeur Full Stack, en participant à la conception et au
            développement d'applications variées. Fort de mon expérience dans le
            développement web, je souhaite également explorer d'autres domaines
            du logiciel.<br />
            Je souhaite m'investir dans des projets techniques stimulants qui me
            permettront de progresser, de développer mes compétences et de
            relever de nouveaux défis.<br />
            Je me projette avec une famille et un revenu me permettant de vivre
            confortablement.<br />
            Je souhaite occuper un poste où je pourrai utiliser divers logiciels
            et langages.
        </p>
    </div>
</template>

<style scoped></style>

<script>
import TitreSection from "../TitreSection.vue";

export default {
    name: "Avenir",
    components: {
        TitreSection,
    },
};
</script>
