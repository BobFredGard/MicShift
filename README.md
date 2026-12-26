<p align="center"><img src="images/icone.png" width="140" alt="Icône de MicShift"></p>

<h1 align="center">MicShift</h1>
<p align="center"><b>Changez de micro sans changer de micro.</b><br>
Chant, studio, guitare électrique et acoustique. Plugin VST3 et AU, et application autonome, pour macOS et Windows.</p>
<p align="center"><a href="https://github.com/BobFredGard/MicShift/releases/latest"><b>⬇ Télécharger la dernière version</b></a></p>

![Une guitare de type Stratocaster, positions manche et milieu](images/guitare.jpg)

MicShift transforme le son de votre micro ou de votre guitare pour le rapprocher d'un autre. Il n'ajoute **aucune latence** et
demande très peu au processeur : environ 1 % d'un cœur sur un Mac M4. Ce qui est éteint n'est pas calculé.

> **À savoir.** Les guitares ont été mises au point en jouant. Les micros chant et studio ont été contrôlés par la mesure,
> pas encore à l'oreille. Les amplis acoustiques et les réverbs sont nouveaux. Vos retours sont les bienvenus dans [Issues](https://github.com/BobFredGard/MicShift/issues).

## Chant et studio

| Chant | Studio |
|---|---|
| ![Micro dynamique de chant](images/chant.jpg) | ![Micro à ruban](images/ruban.jpg) |

- **8 types de micros** : dynamiques de scène, statique de scène, statiques larges à lampe et à transistor, petite membrane,
  ruban, dynamique de diffusion.
- **Distance** : plus vous l'approchez, plus le grave monte, comme avec un vrai micro. **Angle** : l'aigu s'adoucit de côté.
- **Micro d'origine** : indiquez le type du vôtre, MicShift retire sa couleur avant d'ajouter la nouvelle.

Ce sont des types de micros, pas des copies de modèles précis.

## Guitare électrique

![Type Les Paul, vue entière](images/guitare-entiere.jpg)

- **8 guitares types**, plus une personnalisée où vous choisissez et placez les micros.
- **12 micros** simples, P-90 et doubles, calculés d'après leurs valeurs électriques. Réglez le nombre de **tours** de la bobine,
  la longueur du **câble** et la **position** sous les cordes. Doubles en série, en parallèle ou splittés.
- **Positions 2 et 4 de la Strat** : chaque corde y a son propre creux, qui bouge avec les notes. MicShift suit la note jouée pour
  le reproduire. Bouton **Creux 2/4** pour en mettre plus ou moins.
- **Niveau réel** : un micro puissant sort plus fort qu'un simple, et pousse donc plus l'ampli.

## Guitare acoustique

![Guitare acoustique de type Dreadnought](images/acoustique.jpg)

Six modèles : Dreadnought, Folk, Jumbo, Parlor, Classique et Flamenca, à partir d'une guitare électrique ou d'un piézo. Dosez le
piézo et le micro, déplacez le micro, réglez la caisse, l'attaque et la tenue.

### Deux amplis acoustiques

![Ampli acoustique, baffle et deux micros](images/ampli.jpg)

- **Studio 60A**, avec son filtre Couleur, et **Stage 120A**, avec un anti-larsen réglable.
- **Baffle** : faites glisser chaque micro du centre au bord du haut-parleur, et tirez son extrémité pour l'incliner.
- **Stéréo** : deux micros ou deux enceintes, avec un retard jusqu'à 30 ms d'un côté ou de l'autre. La manette **Timbre**
  donne au côté décalé un son différent, pour une stéréo plus large et mieux équilibrée.

## Gate, égaliseurs et compresseurs

| Égaliseur | Compresseur |
|---|---|
| ![Égaliseur passif à lampes](images/eq.jpg) | ![Compresseur FET](images/compresseur.jpg) |

Trois gates (moderne, Gate 241, extracteur de source), deux égaliseurs (moderne, passif à lampes, console à transistors) et deux compresseurs (optique, FET, vari-mu, bus VCA,
moderne). **Faites glisser les blocs** en bas de la fenêtre pour changer leur ordre.

## Réverb

| OSS-3 | Numérique vintage |
|---|---|
| ![Réverb OSS-3](images/reverb.jpg) | ![Réverb numérique vintage](images/reverb-vintage.jpg) |

Quatre réverbs : **OSS-3**, **Numérique vintage** à six programmes, **Plaque d'acier** et **Écho-réverb**, avec 63 préréglages. Elles
servent au chant, au studio et aux guitares acoustiques ; sur une guitare électrique, la réverb vient plutôt de votre ampli.

## Préréglages

![Liste des préréglages de guitare acoustique](images/prereglages.jpg)

- **36 sons prêts à jouer** : 18 pour guitare électrique, 18 pour guitare acoustique, avec leurs amplis, compresseurs et réverbs.
- **Les vôtres** : cliquez sur le nom en haut de la fenêtre, donnez un nom à votre son et enregistrez. Vous pouvez ensuite le
  renommer, le remplacer ou le supprimer. Les flèches ‹ et › passent d'un son à l'autre.
- **Chaque mode a ses réglages** : chant, studio, guitare et acoustique sont séparés, et votre projet garde les quatre.
- **Ma guitare branchée** : gardez le type et la calibration de chacune de vos vraies guitares. Changer de son n'y touche pas.

## Bien démarrer avec une guitare

1. Dans **Guitare d'origine**, choisissez le type de la vôtre et **la position du sélecteur que vous utilisez vraiment**. C'est le
   réglage le plus important : s'il est faux, tout le reste l'est aussi.
2. Choisissez la guitare à simuler, puis sa position.
3. Facultatif : **Calibrer ma guitare**, puis jouez 12 secondes, pour tenir compte de votre instrument précis.
4. Comparez avec le bouton **Écoute**. Sur « source », la simulation est coupée.

Les différences s'entendent mieux en son clair : une forte saturation les réduit, comme avec de vraies guitares.

## Installer

Ces fichiers ne portent pas de signature payante d'Apple ou de Microsoft : votre ordinateur vous avertira la première fois.

### macOS 11 ou plus récent, Apple et Intel

1. Téléchargez **MicShift-mac-installateur.pkg** et ouvrez-le.
2. Si macOS le bloque : **Réglages Système > Confidentialité et sécurité**, puis **Ouvrir quand même** en bas de la page.
3. Relancez votre logiciel de musique.

### Windows 10 et 11, 64 bits

1. Téléchargez **MicShift-windows-installateur.exe** et lancez-le.
2. Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires**, puis **Exécuter quand même**.
3. Relancez votre logiciel de musique, et la recherche de plugins si MicShift n'apparaît pas.

Les fichiers `.zip` servent à la mise à jour automatique et à une installation à la main.

## Mises à jour automatiques

![Message demandant de relancer le logiciel de musique](images/mise-a-jour.jpg)

Quand vous ouvrez sa fenêtre, MicShift cherche une nouvelle version, la vérifie et l'installe. Il vous demande ensuite de
**redémarrer votre logiciel de musique**, qui garde l'ancienne version en mémoire jusque-là. Cliquez sur le numéro de version, en
haut à gauche, pour lire les nouveautés ou **désactiver l'automatisme**. MicShift interroge seulement GitHub et n'envoie ni votre
son, ni vos réglages, ni aucune information sur vous.

## Désinstaller

- **Windows** : Paramètres > Applications.
- **macOS** : supprimez `MicShift.vst3` et `MicShift.component` dans `~/Bibliothèque/Audio/Plug-Ins`, et `MicShift` dans
  `~/Applications`.

## Licence

**Gratuit, y compris pour la musique que vous vendez.** Vous pouvez partager MicShift gratuitement et sans le modifier. Le vendre,
le louer, l'intégrer à un produit ou le modifier demande mon accord écrit. Texte complet : [LICENCE.md](LICENCE.md) ; composants
d'autres auteurs : [LICENCES-TIERS.txt](LICENCES-TIERS.txt).

Une partie du réglage des positions de la Stratocaster vient de mesures sur [EGFxSet](https://zenodo.org/record/7044411)
(Pedroza, Meza, Roman, ISMIR 2022, CC BY 4.0).

Les noms de guitares et de micros cités appartiennent à leurs propriétaires. Ils décrivent le type de son recherché. MicShift
n'est ni affilié à ces marques, ni approuvé par elles. VST est une marque de Steinberg Media Technologies GmbH.
