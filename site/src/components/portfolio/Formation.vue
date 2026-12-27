<template>
    <div id="formation">
        <TitreSection titre="Formation" />

        <div id="chrono_cont">
            <Chronologie
                annee="2028"
                titre="Ingénieur IMAC"
                sous_titre="Image Multimédia Audiovisuel Communication"
            >
                <p>
                    Le cursus Ingénieur IMAC me permet de renforcer mes
                    compétences en développement logiciel notamment Full Stack
                    tout en développant une approche pluridisciplinaire
                    intégrant l'UI/UX, le multimédia interactif et les
                    technologies créatives.
                </p>
            </Chronologie>

            <Chronologie
                annee="2025"
                titre="BUT Informatique"
                sous_titre="Parcours Conception, Développement et Validation d'Applications"
            >
                <p>
                    Le BUT Informatique m'a apporté des compétences en
                    développement logiciel, conception d'applications, bases de
                    données, réseaux et sécurité informatique. Les projets
                    réalisés et les deux stages effectués ont confirmé mon
                    intérêt pour la conception et le développement
                    d'applications, notamment dans le domaine du Full Stack.
                </p>
            </Chronologie>

            <Chronologie
                annee="2022"
                titre="Bac Technologique STI2D"
                sous_titre="Option SIN (Système d'Information et Numérique)"
                :last="true"
            >
                <p>
                    Le Bac STI2D m'a initié aux bases de l'informatique, de
                    l'électronique et de la programmation, confirmant mon
                    intérêt pour le développement.<br />
                    J'ai approfondi mon anglais en prenant l'option classe
                    anglophone en 2<sup>nde</sup> et j'ai obtenu mon Bac avec
                    mention assez bien.
                </p>
            </Chronologie>

            <!--<Chronologie
                annee="2019"
                titre="Collège"
                sous_titre="Option LCE (Langues et Cultures Étrangères)"
                :last="true"
            >
                <p>
                    Au collège, j'ai découvert l'anglais et l'espagnol. J'ai
                    développé un intérêt particulier pour l'anglais, renforcé
                    par l'option LCE en 4<sup>ème</sup> et 3<sup>ème</sup>.
                </p>
            </Chronologie>-->
        </div>
    </div>
</template>

<style scoped>
#chrono_cont {
    gap: var(--gap);
    display: flex;
    flex-direction: column;
}
</style>

<script>
import TitreSection from "../TitreSection.vue";
import Chronologie from "../Chronologie.vue";

export default {
    name: "Formation",
    components: {
        TitreSection,
        Chronologie,
    },
};
</script>
