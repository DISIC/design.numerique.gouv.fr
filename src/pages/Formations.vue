<template>
  <Layout>
    <div class="dg-cover dg-cover--linear fr-mb-6w">
      <div class="dg-cover__container fr-mb-1w">
        <nav
          role="navigation"
          class="fr-breadcrumb"
          aria-label="vous êtes ici :"
        >
          <ol class="fr-breadcrumb__list">
            <li>
              <g-link to="/" class="fr-breadcrumb__link">Accueil</g-link>
            </li>
            <li>
              <a class="fr-breadcrumb__link" aria-current="page">Formations</a>
            </li>
          </ol>
        </nav>
        <h1 class="dg-cover__title">
          <img
            class="dg-picto fr-mr-2w"
            svg-inline
            src="../assets/images/formation-picto.svg"
            aria-hidden="true"
          />Formations
        </h1>
        <p class="fr-text--lead">
          Nos formations courtes vous aident à concevoir des services publics
          numériques simples et accessibles. Elles sont réservées aux agents
          publics : renseignez-vous, inscrivez-vous et visionnez les replays.
        </p>
      </div>
    </div>

    <div class="dg-content dg-content--lg">
      <section class="dg-content fr-px-0 fr-px-md-2w">
        <h2>Nos prochaines sessions</h2>

        <fieldset class="fr-segmented fr-segmented--no-legend fr-mb-4w">
          <legend class="fr-segmented__legend">Mode d'affichage</legend>
          <div class="fr-segmented__elements">
            <div class="fr-segmented__element">
              <input
                type="radio"
                id="mode-liste"
                name="mode-vue"
                value="formation"
                v-model="viewMode"
                @change="viewMode = 'formation'"
              />
              <label class="fr-icon-list-unordered fr-label" for="mode-liste">
                Par formation
              </label>
            </div>
            <div class="fr-segmented__element">
              <input
                type="radio"
                id="mode-date"
                name="mode-vue"
                value="date"
                v-model="viewMode"
                @change="viewMode = 'date'"
              />
              <label class="fr-icon-calendar-line fr-label" for="mode-date">
                Par date
              </label>
            </div>
          </div>
        </fieldset>

        <section v-if="viewMode === 'formation'" class="dg-content fr-mb-6w">
          <ul
            v-if="sessionsByFormation.length > 0"
            class="fr-grid-row fr-grid-row--gutters dg-list-no-decoration"
          >
            <li
              v-for="cours in sessionsByFormation"
              :key="cours.id"
              class="fr-col-12"
            >
              <div class="fr-card fr-enlarge-link">
                <div class="fr-card__body">
                  <div class="fr-card__content">
                    <!-- Titre de la carte -->
                    <h3 class="fr-card__title">
                      <g-link
                        :to="`/formations/${cours.formationSlug}/${cours.coursSlug}/`"
                        class="fr-card__link fr-h6"
                      >
                        {{ cours.coursNom }}
                      </g-link>
                    </h3>

                    <!-- Zone supérieure : badges généraux du cours -->
                    <div v-if="cours.FormationSur2Jours" class="fr-card__start">
                      <ul class="fr-badges-group">
                        <li>
                          <p class="fr-badge fr-badge--sm fr-badge--info">
                            Formation sur 2 jours
                          </p>
                        </li>
                      </ul>
                    </div>

                    <!-- Description principale de la carte -->
                    <p v-if="cours.descriptionCourte" class="fr-card__desc">
                      {{ cours.descriptionCourte }}
                    </p>

                    <!-- Zone inférieure : liste des prochaines dates -->
                    <div class="fr-card__end fr-mt-0">
                      <ul>
                        <li
                          v-for="s in cours.sessions"
                          :key="s.id"
                          class="fr-mb-1v"
                        >
                          <span class="fr-text--bold"
                            >{{ s.dateLabel }}&nbsp;—
                          </span>
                          <p class="fr-badge fr-badge--sm dg-inline-badges">
                            {{ s.lieuDeParticipation }}
                          </p>
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>
              </div>
            </li>
          </ul>

          <p v-else>Aucune session programmée pour le moment.</p>
        </section>

        <section v-else class="dg-content fr-mb-6w">
          <ul v-if="sessionsByDate.length > 0" class="dg-list-no-decoration">
            <li
              v-for="(group, index) in sessionsByDate"
              :key="group.dayKey"
              class="fr-mb-4w"
            >
              <h3 class="fr-h6 fr-my-2w">{{ group.dateLabel }}</h3>

              <ul class="fr-pl-2w">
                <li v-for="s in group.sessions" :key="s.id" class="fr-mb-1w">
                  <div class="fr-mb-1w">
                    <g-link
                      :to="`/formations/${s.formationSlug}/${s.coursSlug}/`"
                      class="fr-link"
                    >
                      <strong>{{ s.coursNom }}</strong>
                    </g-link>
                  </div>

                  <ul class="fr-badges-group fr-mt-1v">
                    <li v-if="s.lieuDeParticipation">
                      <p class="fr-badge fr-badge--sm">
                        {{ s.lieuDeParticipation }}
                      </p>
                    </li>
                    <li v-if="s.FormationSur2Jours">
                      <p class="fr-badge fr-badge--sm fr-badge--info">
                        Formation sur 2 jours
                      </p>
                    </li>
                  </ul>
                </li>
              </ul>

              <!-- Ligne de séparation DSFR (masquée après la dernière date) -->
              <hr
                v-if="index < sessionsByDate.length - 1"
                class="fr-hr fr-mt-4w fr-pb-1v"
              />
            </li>
          </ul>

          <p v-else>Aucune session programmée pour le moment.</p>
        </section>
      </section>

      <section id="formations" class="dg-block fr-mt-8w">
        <div class="dg-content fr-px-2w fr-pt-6w fr-pb-1w">
          <h2 class="fr-mb-4w">Toutes nos formations</h2>
          <div class="filter">
            <p class="filter__name fr-mr-1w fr-mt-1v">Filtrer par format :</p>
            <ul class="filter__list fr-tags-group">
              <li v-for="type in typeList.sort((a, b) => a > b)" :key="type">
                <button
                  class="fr-tag"
                  :id="type"
                  aria-pressed="false"
                  @click="changeTypes($event)"
                >
                  {{ type }}
                </button>
              </li>
            </ul>
          </div>
          <div class="filter fr-mb-4w">
            <p class="filter__name fr-mr-1w fr-mt-1v">Filtrer par thème :</p>
            <ul class="filter__list fr-tags-group">
              <li v-for="tag in tagList.sort((a, b) => a > b)" :key="tag">
                <button
                  class="fr-tag"
                  :id="tag"
                  aria-pressed="false"
                  @click="changeTags($event)"
                >
                  {{ tag }}
                </button>
              </li>
            </ul>
          </div>
          <div
            class="fr-grid-row fr-grid-row--gutters fr-mb-6w"
            aria-live="polite"
          >
            <div
              v-for="{ node } in filterCours"
              :key="node.id"
              class="fr-col-12 fr-col-sm-4"
            >
              <div class="fr-card fr-enlarge-link">
                <div class="fr-card__body">
                  <div class="fr-card__content">
                    <h3 class="fr-card__title">
                      <g-link
                        :to="
                          '/formations/' +
                          node.formation.slug +
                          '/' +
                          node.slug +
                          '/'
                        "
                        class="fr-card__link"
                        >{{ node.nom }}</g-link
                      >
                    </h3>
                    <div class="fr-card__start">
                      <p
                        v-show="
                          futurCours.filter((element) => element == node.id)
                            .length > 0
                        "
                        class="dg-flex-start fr-badge fr-badge--sm fr-badge--new fr-my-1w"
                      >
                        Inscriptions ouvertes
                      </p>
                      <p
                        v-show="
                          futurCours.filter((element) => element == node.id)
                            .length == 0 && node.replay
                        "
                        class="dg-flex-start fr-badge fr-badge--sm fr-my-1w"
                      >
                        Replay disponible
                      </p>
                    </div>
                    <div class="fr-card__end">
                      <p class="fr-card__detail">{{ node.type }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div
              v-show="filterCours.length == 0"
              class="info fr-mt-1w fr-col-12"
            >
              <p>Aucune formation ne correspond aux filtres appliqués</p>
            </div>
          </div>
        </div>
      </section>
      <section class="dg-content dg-contains-list fr-mt-8w fr-px-2w">
        <h2 id="marche-dae" class="fr-h2">
          Le marché de formation de la Direction des achats de l’État
        </h2>
        <p>
          Un marché permet de vous former au numérique... et notamment à
          l’accessibilité numérique. Ce nouveau marché interministériel permet
          de dispenser des formations en présentiel, à distance et sous format
          hybride aux agents de l’État. Les thématiques sont vastes. En plus de
          l'accessibilité, on trouve la cybersécurité, l'IA ou les systèmes
          d’exploitation.
        </p>
        <p>
          Pour en savoir plus, rendez-vous sur la
          <a
            href="https://www.economie.gouv.fr/dae/un-nouveau-marche-interministeriel-pour-renforcer-loffre-de-formations-numeriques-destination"
            target="_blank"
            rel="noreferrer noopener"
            title="page dédiée à ce marché de formation - Nouvelle fenêtre"
            >page dédiée à ce marché de formation</a
          >
          sur le site du Ministère de l’économie.
        </p>
      </section>
      <section class="dg-content dg-contains-list fr-mt-8w fr-px-2w">
        <h2 id="autres-formations" class="fr-h2">
          Autres formations pour un web meilleur
        </h2>
        <p>
          Si vous travaillez dans le numérique public, il existe en ligne des
          formations vous permettant de vous former de manière autonome à
          l’amélioration des services en ligne. La liste ci-dessous répond à
          plusieurs critères :
        </p>
        <ul>
          <li>qualité de la formation ;</li>
          <li>en ligne (pas de présentiel) ;</li>
          <li>autonomie du participant ;</li>
          <li>
            simplicité de l’inscription (pas de marché, convention ou autre) ;
          </li>
          <li>
            gratuité (ou financement de la Direction interministérielle du
            numérique - Dinum).
          </li>
        </ul>
        <p>
          Cette liste n’est pas exhaustive. Elle concerne le design des services
          numériques, l’accessibilité numérique et le numérique
          responsable/écoconception.
        </p>

        <section class="fr-accordion">
          <h3 class="fr-accordion__title">
            <button
              class="fr-accordion__btn"
              aria-expanded="false"
              aria-controls="accordion-1"
            >
              Design des services numériques
            </button>
          </h3>
          <div class="fr-collapse" id="accordion-1">
            <ul class="fr-my-2w">
              <li>
                <a
                  href="https://openclassrooms.com/fr/courses/3013836-initiez-vous-au-design-thinking"
                  title="Initiez-vous au Design - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >Initiez-vous au Design</a
                >
                <ul>
                  <li>
                    Organisme de formation : <strong>OpenClassrooms</strong>
                  </li>
                  <li>Durée : <strong>6h</strong></li>
                </ul>
              </li>
              <li>
                <a
                  href="https://openclassrooms.com/fr/courses/3013856-ux-design-decouvrez-les-fondamentaux"
                  title="UX design : découvrez les fondamentaux - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >UX design&nbsp;: découvrez les fondamentaux</a
                >
                <ul>
                  <li>
                    Organisme de formation : <strong>OpenClassrooms</strong>
                  </li>
                  <li>Durée : <strong>8h</strong></li>
                </ul>
              </li>
            </ul>
          </div>
        </section>

        <section class="fr-accordion">
          <h3 class="fr-accordion__title">
            <button
              class="fr-accordion__btn"
              aria-expanded="false"
              aria-controls="accordion-2"
            >
              Accessibilité numérique
            </button>
          </h3>
          <div class="fr-collapse" id="accordion-2">
            <ul class="fr-my-2w">
              <!--li>
                <a
                  href="https://www.fun-mooc.fr/fr/cours/accessibilite-numerique/"
                  title="L’accessibilité numérique - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >L’accessibilité numérique</a
                >
                <ul>
                  <li>
                    Organisme de formation : <strong>Inria</strong> (Institut
                    national de recherche en sciences et technologies du
                    numérique), France Université numérique
                  </li>
                  <li>Durée : <strong>13h</strong></li>
                </ul>
              </li-->
              <!--li>
                <a
                  href="https://fr.wikiversity.org/wiki/Mise_en_%C5%93uvre_de_l_accessibilite_numerique"
                  title="Mise en œuvre de l’accessibilité numérique - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >Mise en œuvre de l’accessibilité numérique</a
                >
                <ul>
                  <li>Organisme de formation : <strong>Wikiversité</strong></li>
                  <li>Durée : <strong>14h</strong></li>
                  <li>
                    La formation fait référence à la précédente version du
                    Référentiel général d’amélioration de l’accessibilité (RGAA)
                    mais garde toute sa pertinence.
                  </li>
                </ul>
              </li-->
              <li>
                <a
                  href="https://mentor.gouv.fr/catalog/314"
                  title="L’accessibilité numérique selon votre métier - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >L’accessibilité numérique selon votre métier</a
                >
                <ul>
                  <li>
                    Organisme de formation : <strong>Atalan</strong> (licence
                    d’utilisation accordée au Service d’information du
                    Gouvernement)
                  </li>
                  <li>
                    Durée : <strong>1h20 à 8h</strong> suivant les modules
                    choisis
                  </li>
                  <li>
                    Réservé aux agents de l’État ayant accès à la
                    <a
                      href="https://mentor.gouv.fr/login/index.php"
                      title="plateforme Mentor - Nouvelle fenêtre"
                      target="_blank"
                      rel="noreferrer noopener"
                      >plateforme Mentor</a
                    >.
                  </li>
                </ul>
              </li>
              <li>
                <a
                  href="https://mentor.gouv.fr/catalog/262"
                  title="L’essentiel de l’accessibilité de la communication de l’État - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >L’essentiel de l’accessibilité de la communication de
                  l’État</a
                >
                <ul>
                  <li>
                    Organisme de formation :
                    <strong>Services du Premier Ministre</strong>
                  </li>
                  <li>Durée : <strong>3h30</strong></li>
                  <li>
                    Réservé aux agents de l’État ayant accès à la
                    <a
                      href="https://mentor.gouv.fr/login/index.php"
                      title="plateforme Mentor - Nouvelle fenêtre"
                      target="_blank"
                      rel="noreferrer noopener"
                      >plateforme Mentor</a
                    >.
                  </li>
                </ul>
              </li>
              <li>
                <a
                  href="https://mentor.gouv.fr/local/catalog/pages/training.php?trainingid=1405"
                  title="L’accessibilité numérique des sites et applications web : Game of code- Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >L’accessibilité numérique des sites et applications web :
                  <span lang="en">Game of code</span></a
                >
                <ul>
                  <li>
                    Organisme de formation :
                    <strong
                      >Centre Interministériel des Services Informatiques
                      relatifs aux Ressources Humaines</strong
                    >
                  </li>
                  <li>Durée : <strong>2h</strong></li>
                  <li>
                    Réservé aux agents de l’État ayant accès à la
                    <a
                      href="https://mentor.gouv.fr/login/index.php"
                      title="plateforme Mentor - Nouvelle fenêtre"
                      target="_blank"
                      rel="noreferrer noopener"
                      >plateforme Mentor</a
                    >
                    ou ayant accès aux formations de l’Institut de la gestion
                    publique et du développement économique (IGPDE) (<a
                      href="https://catalogue.igpde.finances.gouv.fr/1528-laccessibilite-numerique-des-sites-et-applications-web-game-of-code.html?search_query=accessibilite&results=6"
                      >catalogue.igpde.finances.gouv.fr</a
                    >).
                  </li>
                </ul>
              </li>
            </ul>

            <!--li><a href="https://www.fun-mooc.fr/en/cours/accessibilite-numerique/" title="L’accessibilité numérique - Nouvelle fenêtre" target="_blank" rel="noreferrer noopener">L’accessibilité numérique</a>. Ce <abbr title="Massive Open Online Course" lang="en">MOOC</abbr> est un cours généraliste d’introduction à l’accessibilité numérique. Il est disponible en mode « Archivé ouvert » et nécessite une inscription.</li>
              <li><a href="https://fr.wikiversity.org/wiki/Mise_en_%C5%93uvre_de_l_accessibilite_numerique" title="Mise en œuvre de l’accessibilité numérique - Nouvelle fenêtre" target="_blank" rel="noreferrer noopener">Mise en œuvre de l’accessibilité numérique</a>, 14 heures, gratuit.</li>
              <li>Si vous êtes agent de l’État et avez accès à la plateforme Mentor, deux parcours sont disponibles :
                <ul>
                  <li><a href="https://mentor.gouv.fr/catalog/314" title="L’accessibilité numérique selon votre métier - Nouvelle fenêtre" target="_blank" rel="noreferrer noopener">L’accessibilité numérique selon votre métier</a>, de 1h20 à 8h suivant les modules choisis dans le parcours, gratuit.</li>
                  <li><a href="https://mentor.gouv.fr/catalog/262" title="L’essentiel de l’accessibilité de la communication de l’État - Nouvelle fenêtre" target="_blank" rel="noreferrer noopener">L’essentiel de l’accessibilité de la communication de l’État</a>, 3h30, gratuit.</li>
                </ul>
              </li>
              <li>Si vous êtes agent de l’État et avez accès aux formations de l’IGPDE, un parcours à destination des profils « maîtrise d’œuvre » est disponible : <a href="https://catalogue.igpde.finances.gouv.fr/878-appliquer-l-accessibilite-aux-interfaces-web.html" title="Appliquer l'accessibilité aux interfaces web - Nouvelle fenêtre" target="_blank" rel="noreferrer noopener">Appliquer l'accessibilité aux interfaces web</a>, 3 jours.
              </li-->
          </div>
        </section>

        <section class="fr-accordion">
          <h3 class="fr-accordion__title">
            <button
              class="fr-accordion__btn"
              aria-expanded="false"
              aria-controls="accordion-3"
            >
              Écoconception
            </button>
          </h3>
          <div class="fr-collapse" id="accordion-3">
            <ul class="fr-my-2w">
              <li>
                <a
                  href="https://mentor.gouv.fr/catalog/3087"
                  title="L’impact environnemental du numérique : comment agir ? - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >L’impact environnemental du numérique : comment agir ?</a
                >
                <ul>
                  <li>
                    Organisme de formation :
                    <strong
                      >Direction interministérielle du numérique - Mission
                      Numérique Écoresponsable</strong
                    >
                  </li>
                  <li>Durée : <strong>1h</strong></li>
                  <li>
                    Réservé aux agents de l’État ayant accès à la
                    <a
                      title="plateforme Mentor - Nouvelle fenêtre"
                      target="_blank"
                      rel="noreferrer noopener"
                      href="https://mentor.gouv.fr/login/index.php"
                      >plateforme Mentor</a
                    >
                  </li>
                </ul>
              </li>
              <li>
                <a
                  href="https://mentor.gouv.fr/catalog/2825"
                  title="Découvrir les impacts environnementaux du numérique  - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >Découvrir les impacts environnementaux du numérique –
                  <span lang="en">Serious Game</span></a
                >
                <ul>
                  <li>
                    Organisme de formation :
                    <strong
                      >Direction interministérielle du numérique - Mission
                      Numérique Écoresponsable</strong
                    >
                  </li>
                  <li>Durée : 50min</li>
                  <li>Jusqu’au 22/09/2025</li>
                  <li>
                    Réservé aux agents de l’État ayant accès à la
                    <a
                      title="plateforme Mentor - Nouvelle fenêtre"
                      target="_blank"
                      rel="noreferrer noopener"
                      href="https://mentor.gouv.fr/login/index.php"
                      >plateforme Mentor</a
                    >
                  </li>
                </ul>
              </li>
              <li>
                <a
                  href="https://www.fun-mooc.fr/fr/cours/impacts-environnementaux-du-numerique/"
                  title="Les impacts environnementaux du numérique - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >Les impacts environnementaux du numérique</a
                >
                <ul>
                  <li>
                    Organisme de formation : <strong>Inria</strong> (Institut
                    national de recherche en sciences et technologies du
                    numérique), France Université numérique
                  </li>
                  <li>Durée : <strong>5h</strong></li>
                </ul>
              </li>
            </ul>
          </div>
        </section>

        <section class="fr-accordion">
          <h3 class="fr-accordion__title">
            <button
              class="fr-accordion__btn"
              aria-expanded="false"
              aria-controls="accordion-4"
            >
              Qualité web
            </button>
          </h3>
          <div class="fr-collapse" id="accordion-4">
            <ul class="fr-my-2w">
              <li>
                <a
                  href="https://www.opquast.com/certification/"
                  title="Certification Qualité web - Nouvelle fenêtre"
                  target="_blank"
                  rel="noreferrer noopener"
                  >Certification Qualité web</a
                >
                <ul>
                  <li>Organisme de formation : <strong>Opquast</strong></li>
                  <li>Durée : <strong>14h</strong></li>
                  <li>
                    Coût : financé par la Dinum pour les agents publics, dans la
                    limite des places disponibles. Pour en bénéficier, contacter
                    <strong>formation[a]design.numerique.gouv.fr</strong>.
                  </li>
                </ul>
              </li>
            </ul>
          </div>
        </section>

        <p class="fr-mt-8w fr-pr-1w">
          Vous pouvez aussi consulter et partager les vidéos de sensibilisation
          à l’accessibilité numérique sur
          <a
            href="https://www.youtube.com/playlist?list=PLzwHdQWfGYgaOs3drhozCyHWW4pVO4Skw"
            title="youtube - Nouvelle fenêtre"
            target="_blank"
            rel="noreferrer noopener"
            >YouTube</a
          >, également visibles <strong>et</strong> téléchargeables sur
          <a
            href="https://tube.numerique.gouv.fr/c/designgouv/videos?s=1"
            title="peertube - Nouvelle fenêtre"
            target="_blank"
            rel="noreferrer noopener"
            >PeerTube</a
          >.
        </p>
      </section>
    </div>
  </Layout>
</template>

<page-query>
  query {
    allFormation {
      edges {
        node {
          id
          nom
          rang
          slug
          publier
          cours {
            id
            publier
          }
        }
      }
    },
    allCours {
      edges {
        node {
          id
          nom
          descriptionCourte
          rang
          slug
          type
          replay
          tags
          publier
          formation {
            id
            nom
            slug
          }
          sessions {
            id
            date
            ouverte
            debut
            fin
            lieu
            Formation_sur_2_jours
          }
        }
      }
    }
  }
</page-query>

<script>
export default {
  data() {
    return {
      types: [],
      tags: [],
      viewMode: "formation", // "formation" ou "date"
    };
  },
  mounted() {
    var type = this.$route.query.type;
    var tag = this.$route.query.tag;
    if (type) {
      var button = document.getElementById(type);
      if (button) {
        button.setAttribute("aria-pressed", "true");
        this.types.push(type);
      }
    }
    if (tag) {
      var button = document.getElementById(tag);
      if (button) {
        button.setAttribute("aria-pressed", "true");
        this.tags.push(tag);
      }
    }
  },
  methods: {
    changeTypes: function (event) {
      if (event.target.attributes["aria-pressed"].value == "false") {
        this.types.push(event.target.id);
      } else if (event.target.attributes["aria-pressed"].value == "true") {
        const index = this.types.indexOf(event.target.id);
        if (index > -1) {
          this.types.splice(index, 1);
        }
      }
    },
    changeTags: function (event) {
      if (event.target.attributes["aria-pressed"].value == "false") {
        this.tags.push(event.target.id);
      } else if (event.target.attributes["aria-pressed"].value == "true") {
        const index = this.tags.indexOf(event.target.id);
        if (index > -1) {
          this.tags.splice(index, 1);
        }
      }
    },
    formatDate: function (timestampMs) {
      return new Intl.DateTimeFormat("fr-FR", {
        weekday: "long",
        day: "numeric",
        month: "long",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit",
      }).format(new Date(timestampMs));
    },
  },
  computed: {
    sortedFormations: function () {
      return this.$page.allFormation.edges
        .filter((formation) => formation.node.publier)
        .sort((a, b) => a.node.rang - b.node.rang);
    },
    filterCours: function () {
      const someTypes = this.types.length > 0;
      const someTags = this.tags.length > 0;

      // Attribution d'un rang de priorité selon le statut :
      // 1 : Inscriptions ouvertes (en premier)
      // 2 : Formations sans badge (ni inscriptions ouvertes, ni replay)
      // 3 : Replay disponible (à la fin)
      const getPriority = (node) => {
        if (this.futurCours.includes(node.id)) return 1;
        if (node.replay) return 3;
        return 2;
      };

      return this.$page.allCours.edges
        .filter((edge) => {
          if (!edge.node.publier) return false;

          const testType = this.types.indexOf(edge.node.type) > -1;
          const testTag = edge.node.tags.some(
            (tag) => this.tags.indexOf(tag) > -1,
          );

          if (someTypes && !someTags) return testType;
          if (!someTypes && someTags) return testTag;
          if (someTypes && someTags) return testType && testTag;
          return true;
        })
        .sort((a, b) => {
          const priorityDiff = getPriority(a.node) - getPriority(b.node);

          // Tri selon le statut (Ouvertes -> Autres -> Replay)
          if (priorityDiff !== 0) return priorityDiff;

          // À statut égal, tri par rang d'origine
          return a.node.rang - b.node.rang;
        });
    },
    futurCours: function () {
      var futurList = [];
      this.$page.allCours.edges.forEach((cours) => {
        var futur = cours.node.sessions.filter(
          (session) =>
            session.ouverte && new Date(session.date * 1000) > Date.now(),
        );
        futur.length > 0 ? futurList.push(cours.node.id) : null;
      });
      return futurList;
    },
    typeList: function () {
      var list = [];
      this.$page.allCours.edges.forEach((cours) => {
        if (list.indexOf(cours.node.type) == -1) {
          list.push(cours.node.type);
        }
      });
      return list;
    },
    tagList: function () {
      var list = [];
      this.$page.allCours.edges.forEach((cours) => {
        cours.node.tags.forEach((tag) => {
          if (list.indexOf(tag) == -1) {
            list.push(tag);
          }
        });
      });
      return list;
    },
    sessionsByDate: function () {
      const allSessions = [];
      const now = Date.now();

      // 1. Récupération de toutes les sessions ouvertes à venir
      this.$page.allCours.edges.forEach(({ node: cours }) => {
        if (cours.publier && cours.sessions) {
          cours.sessions.forEach((session) => {
            const sessionDateMs = session.date * 1000;
            if (session.ouverte && sessionDateMs > now) {
              allSessions.push({
                id: session.id,
                dateMs: sessionDateMs,
                coursNom: cours.nom,
                coursSlug: cours.slug,
                formationNom: cours.formation.nom,
                formationSlug: cours.formation.slug,
                lieuDeParticipation: session.lieu,
                debut: session.debut,
                fin: session.fin,
                FormationSur2Jours: session.Formation_sur_2_jours,
              });
            }
          });
        }
      });

      // 2. Tri chronologique
      allSessions.sort((a, b) => a.dateMs - b.dateMs);

      // 3. Regroupement par jour
      const groups = [];
      allSessions.forEach((session) => {
        const dayKey = new Date(session.dateMs).toISOString().split("T")[0];

        const dateLabel = new Intl.DateTimeFormat("fr-FR", {
          weekday: "long",
          day: "numeric",
          month: "long",
          year: "numeric",
        }).format(new Date(session.dateMs));

        let existingGroup = groups.find((g) => g.dayKey === dayKey);
        if (!existingGroup) {
          existingGroup = {
            dayKey,
            dateLabel: dateLabel.charAt(0).toUpperCase() + dateLabel.slice(1),
            sessions: [],
          };
          groups.push(existingGroup);
        }

        existingGroup.sessions.push(session);
      });

      return groups;
    },
    sessionsByFormation: function () {
      const formationsList = [];
      const now = Date.now();

      this.$page.allCours.edges.forEach(({ node: cours }) => {
        if (cours.publier && cours.sessions) {
          const validSessions = cours.sessions
            .filter((session) => session.ouverte && session.date * 1000 > now)
            .map((session) => {
              const sessionDateMs = session.date * 1000;
              const startDate = new Date(sessionDateMs);
              const isTwoDays = session.Formation_sur_2_jours;

              let dateLabel = "";

              if (isTwoDays) {
                // Calcul du jour suivant (+ 1 jour calendaire)
                const endDate = new Date(startDate);
                endDate.setDate(startDate.getDate() + 1);

                const sameMonth = startDate.getMonth() === endDate.getMonth();
                const sameYear =
                  startDate.getFullYear() === endDate.getFullYear();

                // Formatage du 1er jour : "mercredi 6" (ou avec mois/année si changement)
                const startOptions = { weekday: "long", day: "numeric" };
                if (!sameMonth) startOptions.month = "long";
                if (!sameYear) startOptions.year = "numeric";

                const startPart = new Intl.DateTimeFormat(
                  "fr-FR",
                  startOptions,
                ).format(startDate);

                // Formatage du 2e jour : toujours complet ("jeudi 7 janvier 2027")
                const endPart = new Intl.DateTimeFormat("fr-FR", {
                  weekday: "long",
                  day: "numeric",
                  month: "long",
                  year: "numeric",
                }).format(endDate);

                dateLabel = `${startPart} et ${endPart}`;
              } else {
                // Formatage classique sur 1 jour
                dateLabel = new Intl.DateTimeFormat("fr-FR", {
                  weekday: "long",
                  day: "numeric",
                  month: "long",
                  year: "numeric",
                }).format(startDate);
              }

              return {
                id: session.id,
                dateMs: sessionDateMs,
                dateLabel:
                  dateLabel.charAt(0).toUpperCase() + dateLabel.slice(1),
                lieuDeParticipation: session.lieu,
                FormationSur2Jours: isTwoDays,
                debut: session.debut,
                fin: session.fin,
              };
            })
            .sort((a, b) => a.dateMs - b.dateMs);

          if (validSessions.length > 0) {
            formationsList.push({
              id: cours.id,
              coursNom: cours.nom,
              descriptionCourte: cours.descriptionCourte,
              coursSlug: cours.slug,
              formationNom: cours.formation.nom,
              formationSlug: cours.formation.slug,
              FormationSur2Jours: Boolean(
                validSessions.some((s) => s.FormationSur2Jours),
              ),
              sessions: validSessions,
            });
          }
        }
      });

      return formationsList.sort(
        (a, b) => a.sessions[0].dateMs - b.sessions[0].dateMs,
      );
    },
  },
  metaInfo: {
    title: "Les formations",
    meta: [
      {
        name: "description",
        content:
          "Nos formations courtes vous aident à concevoir des services publics numériques simples et accessibles. Elles sont réservées aux agents publics : renseignez-vous, inscrivez-vous et visionnez les replays.",
      },
      {
        property: "og:title",
        content: "Les formations - DesignGouv",
      },
      {
        property: "og:description",
        content:
          "Nos formations courtes vous aident à concevoir des services publics numériques simples et accessibles. Elles sont réservées aux agents publics : renseignez-vous, inscrivez-vous et visionnez les replays.",
      },
      {
        property: "og:image",
        content:
          "https://design.numerique.gouv.fr/assets/meta-images/designgouv.png",
      },
    ],
  },
};
</script>

<style lang="scss" scoped>
.fr-card__title .fr-card__link {
  font-size: 1rem;
  line-height: 1.5;
}

.filter {
  display: flex;

  &__name {
    flex-shrink: 0;
  }
}

.info {
  background-color: white;

  p {
    text-align: center;
    margin: 0.5rem;
  }
}
</style>
