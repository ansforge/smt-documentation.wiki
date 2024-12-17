<html>
<body>
<!--StartFragment--><h1 class="mb-4 sp_section_title_header" style="font-family: Georgia, Garamond, serif; margin-top: 25px; margin-bottom: 2.5rem; font-size: 1.5625rem; display: block; font-weight: 500; color: rgb(30, 30, 31); line-height: 1.2em; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Modèle de données du Référentiel Unique d'Interopérabilité du Médicament (RUIM)</h1><div style="color: rgb(0, 0, 0); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><b>Date de création :<span> </span></b>2022-03-01<br><b>Dernière modification :<span> </span></b>2024-10-01<br><b>Version :<span> </span></b>?? version ??<br><b>Auteur :<span> </span></b>Le modèle du référentiel a été élaboré par l’ANS, le LIMICS (INSERM 1142), le CHU de Rouen (D2IM) et la société SPARNA sur la base des modèles existants (BDPM et IDMP).<br><b>Editeur :<span> </span></b>ANS<br><b id="formats">Télécharger les données :</b><div><span class="sp_serialization_badge" style="margin-right: 0.5em;"><a href="https://smt.esante.gouv.fr/.../ruim.ttl" target="_blank" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;"><img src="https://img.shields.io/badge/Format-TTL-blue.png" alt="TTL"></a></span></div><br></div><div class="sp_section_title_toc toc" style="font-family: Georgia, Garamond, serif; position: fixed; top: 0px; left: 0px; font-size: small; padding: 10px; width: auto; border-right: 2px solid rgb(238, 238, 238); bottom: 0px; overflow-y: scroll; background-color: white; max-width: 255px; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 id="index" style="margin: 25px 0px 10px;"><a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="#" href="#index" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; opacity: 0; -webkit-font-smoothing: antialiased; cursor: pointer; position: absolute; margin-left: -1.25em; padding-right: 0.25em; padding-left: 0.25em;"></a>Table des Matières</h2><ul role="list" class="sp_list_toc ul_type_none t-x-mode" style="margin-top: 0px; margin-bottom: 1rem; list-style-type: none; padding-left: 0px;"><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#prefixes" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Espaces de nom</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#diagrams" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Diagrammes</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#description" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Description</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#documentation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Documentation du modèle</a><ul role="list" class="ul_type_none sp_list_toc_l2" style="margin-top: 0px; margin-bottom: 1rem; list-style-type: none; padding-left: 10px;"><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:AccesDerogatoire" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Accès dérogatoire</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Autorisation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Autorisation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:ExceptionPrescriptionDC" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Cause de l'exception à la prescription en DC</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:CauseDeNonVirtualisation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Cause de la non virtualisation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:DosagePresentation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Dosage de présentation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:DosageConcentration" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Dosage en concentration</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Element" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Elément</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:ElementPresentation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Elément Présentation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Evenement" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Evènement</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:ExpressionDeDosage" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Expression de dosage</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Forme" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Forme</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:GroupeGenerique" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Groupe générique</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:BlankNode_LabelWithDates" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Libellé historique</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:NiveauPrescriptibilite" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Niveau de Prescriptibilité</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:NiveauVirtualisation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Niveau de Virtualisation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Organisation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Organisation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:PPhParSubstance" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">PhPID1 : Produit pharmaceutique par substance</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:PPhParSubstanceDosage" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">PhPID2 : Produit pharmaceutique par substance et dosage</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:PPhParSubstanceForme" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">PhPID3 : Produit pharmaceutique par substance et forme</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:PPhParSubstanceDosageForme" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">PhPID4 : Produit pharmaceutique par substance, dosage et forme</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:PrescriptionEnDC" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Prescription en dénomination commune</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Presentation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Présentation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:SpecialitePharmaceutique" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Spécialité pharmaceutique</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:StatutSpecialite" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Statut de Spécialité</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Substance" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Substance</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:TypeEvenement" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Type d'évènement</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:TypeContenant" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Type de contenant</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:TypeProcedure" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Type de procédure</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Unite" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Unité</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:UniteCommuneDeDispensation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Unité commune de dispensation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:UniteDePresentation" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Unité de présentation</a></li><li style="display: list-item; text-align: -webkit-match-parent;"><a href="#med:Voie" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; cursor: pointer;">Voie (d'administration)</a></li></ul></li></ul></div><div class="row mt-3" style="color: rgb(0, 0, 0); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="col"><section><h2 id="prefixes" class="sp_section_subtitle" style="margin: 0px 0px 0.5rem; font-family: Georgia, Garamond, serif; display: block; font-weight: 500; color: rgb(30, 30, 31); line-height: 1.2em;"><a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="#" href="#prefixes" style="color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; opacity: 0; -webkit-font-smoothing: antialiased; cursor: pointer; position: absolute; margin-left: -1.25em; padding-right: 0.25em; padding-left: 0.25em;"></a>Espaces de nom</h2>
Préfixe | Espace de nom
-- | --
cdt | https://w3id.org/cdt/
dct | http://purl.org/dc/terms/
med | http://data.esante.gouv.fr/ansm/medicament/
owl | http://www.w3.org/2002/07/owl#
rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns#
rdfs | http://www.w3.org/2000/01/rdf-schema#
skos | http://www.w3.org/2004/02/skos/core#
skosxl | http://www.w3.org/2008/05/skos-xl#
xsd | http://www.w3.org/2001/XMLSchema#

</section></div></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>Modèle de données du Référentiel Unique d'Interopérabilité du Médicament (RUIM)
Date de création : 2022-03-01
Dernière modification : 2024-10-01
Version : ?? version ??
Auteur : Le modèle du référentiel a été élaboré par l’ANS, le LIMICS (INSERM 1142), le CHU de Rouen (D2IM) et la société SPARNA sur la base des modèles existants (BDPM et IDMP).
Editeur : ANS
Télécharger les données :
TTL

Table des Matières
[Espaces de nom](https://github.com/ansforge/smt-documentation/wiki/_new#prefixes)
[Diagrammes](https://github.com/ansforge/smt-documentation/wiki/_new#diagrams)
[Description](https://github.com/ansforge/smt-documentation/wiki/_new#description)
[Documentation du modèle](https://github.com/ansforge/smt-documentation/wiki/_new#documentation)
[Accès dérogatoire](https://github.com/ansforge/smt-documentation/wiki/_new#med:AccesDerogatoire)
[Autorisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation)
[Cause de l'exception à la prescription en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExceptionPrescriptionDC)
[Cause de la non virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:CauseDeNonVirtualisation)
[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
[Elément](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element)
[Elément Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation)
[Evènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement)
[Expression de dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage)
[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
[Groupe générique](https://github.com/ansforge/smt-documentation/wiki/_new#med:GroupeGenerique)
[Libellé historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:BlankNode_LabelWithDates)
[Niveau de Prescriptibilité](https://github.com/ansforge/smt-documentation/wiki/_new#med:NiveauPrescriptibilite)
[Niveau de Virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:NiveauVirtualisation)
[Organisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Organisation)
[PhPID1 : Produit pharmaceutique par substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance)
[PhPID2 : Produit pharmaceutique par substance et dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage)
[PhPID3 : Produit pharmaceutique par substance et forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceForme)
[PhPID4 : Produit pharmaceutique par substance, dosage et forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme)
[Prescription en dénomination commune](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC)
[Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
[Statut de Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:StatutSpecialite)
[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
[Type d'évènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeEvenement)
[Type de contenant](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeContenant)
[Type de procédure](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeProcedure)
[Unité](https://github.com/ansforge/smt-documentation/wiki/_new#med:Unite)
[Unité commune de dispensation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation)
[Unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteDePresentation)
[Voie (d'administration)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie)
Espaces de nom
Préfixe	Espace de nom
cdt	https://w3id.org/cdt/
dct	http://purl.org/dc/terms/
med	http://data.esante.gouv.fr/ansm/medicament/
owl	http://www.w3.org/2002/07/owl#
rdf	http://www.w3.org/1999/02/22-rdf-syntax-ns#
rdfs	http://www.w3.org/2000/01/rdf-schema#
skos	http://www.w3.org/2004/02/skos/core#
skosxl	http://www.w3.org/2008/05/skos-xl#
xsd	http://www.w3.org/2001/XMLSchema#

Diagrammes

Description
Description générale
Ce diagramme fait apparaitre 3 “sous-référentiels” autonomes :

Le référentiel des [Spécialités pharmaceutiques](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique), avec leurs [Unités Communes de Dispensation (UCD)](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation) et leurs [Présentations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation). Les Présentations sont d’ailleurs les entités qui permettent de faire les liens “en étoile” avec les autres parties du référentiel.

Le référentiel des produits pharmaceutiques, qui définit des catégories en fonction de “la composition quantitative et qualitative des médicaments dans la forme galénique approuvée pour l’administration”. Ces catégories sont désignées par l’acronyme “PhPID” (Pharmaceutical Product Identifier) ; elles sont définies à des niveaux de granularité différents :

[PhPID 1](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance) : par la/les substance(s) active(s) seulement (composition qualitative) (“Paracétamol”).
[PhPID 2](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage) : par la/les substance(s) active(s) et son/leur dosages (composition qualitative et quantitative) (“Paracétamol 500 mg”)
[PhPID 3](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceForme) : par la/les substance(s) active(s) et la forme (composition qualitative avec la forme galénique) (“Paracétamol comprimé” ou “Paracétamol suspension buvable”)
[PhPID 4](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme) : par la/les substance(s) active(s) et son/leur dosages et la forme galénique) (“Paracétamol 500 mg comprimé”, “Paracétamol 500 mg suspension buvable”).
Le référentiel de [prescriptions en dénomination commune](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC) (ou “prescriptions en DC”) qui spécifie des caractéristiques normalisées des prescriptions ("Paracétamol 500 mg comprimé voie orale", "Paracétamol 500 mg poudre (pour suspension buvable) voie orale").

Ces 3 parties sont chacune définies de façon formelle sur des caractéristiques communes :

Les [substances](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance) (substances actives ou fractions thérapeutiques)
Les [formes](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme) (formes manufacturées dans les libellés de prescription, formes administrables dans les produits pharmaceutiques)
Les [voies d’administration](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie)
Les [unités de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteDePresentation) (seulement pour les prescriptions en DC)
Les dosages, ceux-ci étant de 2 sortes :
Les [dosages concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration) : concentration de la substance par unité de volume ou de poids et indépendamment d’une quantité totale (“5 mg/mL”) (voir tableau ci-dessous).
Les [dosages présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation) : quantité de substance totale, éventuellement par rapport à la quantité totale d’une présentation (“300 mg” (pour un comprimé) ou “25 mg / 5 mL”(pour un flacon de 5 ml))
L’utilisation combinée des dosages présentation et dosages concentration est fonction de la forme des médicaments (on aura parfois seulement un dosage de présentation - avec ou sans quantité totale de la présentation, parfois seulement un dosage de concentration, parfois les deux). On se reportera aux diagrammes de modélisation détaillée ci-dessous.

Les 3 parties sont articulées les unes avec les autres :

Les [Présentations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation) sont classifiées dans les catégories des produits pharmaceutiques (PhPID)
Les [Présentations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation) peuvent être [prescrites par les libellés des prescriptions en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:prescriptibleComme)
Les [prescriptions en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC) sont [classifiées dans les catégories de PhPID](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:classementSubstanceDosageForme)
La description formelle de chacune des 3 parties sur les mêmes caractéristiques peut permettre d’automatiser ces liens d’articulation (regrouper automatiquement les Présentations dans les catégories des PhPID et les prescriptions en DC, regrouper automatiquement les prescriptions en DC sur les catégories des PhPIDs).

Modélisation du triangle Spécialité / UCD / Présentation
Le schéma suivant donne le détail de l'articulation entre les trois entités [Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique), [UCD](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation) et [Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation).

Triangle Spécialités/UCD/Présentation

Modélisation de la composition des articles manufacturés
La description de la composition et des dosages des articles manufacturés se décompose en 4 niveaux:

La composition qualitative des spécialités et des éléments
L’identification des [substances actives](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:substanceActive) (effectivement présentes dans la boite), des éventuelles [fractions thérapeutiques](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:fractionTherapeutique), et des [substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:substancePortantLeDosage) dans une spécialité. La/les substances qui portent le dosage sont soit des substances actives, soit des fractions thérapeutiques. Les substances indiquées ne sont pas ordonnées.

Comme sur la spécialité, les éléments indiquent quelle(s) sont leur(s) [substance(s) active(s)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:substanceActive), leur(s) éventuelle(s) [fraction(s) thérapeutique(s)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:fractionTherapeutique), et quelles sont |la/les substance(s) qui porte(nt) leur dosage](#med:Element_med:substancePortantLeDosage).

La composition qualitative des spécialités et des élements est décrite dans le diagramme suivant :

Composition qualitative des spécialités et des éléments

La composition quantitative non structurée des éléments
Chaque élément est associé à au moins une [expression de dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage) “brute” qui est l’expression de dosage d’une substance dans l’élément, telle que fournie par l’ANSM et donnée indépendamment du volume ou de la masse totale du contenant (qui est une information portée par la présentation).

La composition quantitative structurée des éléments de Spécialité et des éléments de Présentation
La Spécialité ne portant pas l'information de la quantité de conditionnement, qui est une information propre à chaque Présentation, les [éléments de Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element) portent une information de [dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:dosageConcentration) uniquement. Les [éléments de Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation), quant à eux, portent l'information de [dosage présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation_med:dosagePresentation) particulier pour cette présentation, qui peut varier en fonction par exemple du volume totale du flacon ou de l'ampoule de la Présentation.

La composition quantitative des Présentations elles-mêmes
Les[dosages présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation) et [dosages concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration) sont également exprimés au niveau des Présentations.

Composition quantitative structurée des éléments et des présentations

Modélisation des PhPIDs
Les produits pharmaceutiques sont définis, en fonction de leur niveau d’abstraction, par :

Les substances qui portent le dosage dans le produit pharmaceutique ([PhPID1](https://github.com/ansforge/smt-documentation/wiki/(#med:PPhParSubstance)))
Les substances qui portent le dosage dans le produit pharmaceutique + les dosages présentation et concentration de ce produit ([PhPID2](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage))
Les substances qui portent le dosage dans le produit pharmaceutique + la forme administrable de ce produit pharmaceutique ([PhPID3](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceForme))
Les substances qui portent le dosage dans le produit pharmaceutique + les dosages présentation et concentration de ce produit + les dosages présentation et concentration de ce produit ([PhPID4](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme))
Chaque niveau de finesse “précise” le niveau d’abstraction supérieur.

Modélisation des autorisations
La modélisation des [autorisations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation) sur les spécialités permet une double lecture :

Une lecture statique et instantanée directement sur la spécialité, avec :
Un attribut booléen permettant de savoir si la spécialité est active ou non
Les dates d’activité (début et fin – le cas échéant) de la spécialité
Son statut courant (active, archivée, suspendue, etc.)
Son régime de procédure courant
Une lecture dynamique sous forme d’une série d’évènements réglementaires datés associés à la spécialité. Chaque évènement est caractérisé avec son type et sa date d’effet. Les [Autorisations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation) sont les évènements principaux de cette série d’évènements réglementaires.
Note : dans les tableaux ci-dessous, les attributs effectivement renseignés dans laversion actuelle du référentiel sont surlignés en vert.

Documentation du modèle
Accès dérogatoire
http://data.esante.gouv.fr/ansm/medicament/AccesDerogatoire
Les événements d'accès dérogatoires sont des [événements](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement) qui représentent l’affectation d’une indication codée à la spécialité, pour les accès compassionels (AAC), précoces (AAP), ou les cadres de prescription compassionnelle (CPC).

Type de noeud : IRI
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/AccesDerogatoire_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:AccesDerogatoire }
Nom de la propriété	URI	Valeur attendue	Card.	Description
Properties from [Accès dérogatoire](https://github.com/ansforge/smt-documentation/wiki/_new#med:AccesDerogatoire)
indication (code)	[med:codeIndication](http://data.esante.gouv.fr/ansm/medicament/codeIndication)	xsd:string
1..1
Le code de l'indication. Ce n'est pas un identifiant unique global, c'est un numéro séquentiel ajouté aux 4 premières lettre de la DCI quand elle existe. C'est le couple CIS+Code indication qui forme un identifiant unique.
indication (texte)	[med:texteIndication](http://data.esante.gouv.fr/ansm/medicament/texteIndication)	xsd:string
1..1
La description de l'indication.
Properties from [Evènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement)
concerne	[med:concerne](http://data.esante.gouv.fr/ansm/medicament/concerne)	[med:SpecialitePharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique) ou [med:Presentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..1
Référence à la Spécialité ou à la Présentation concernée par cet évènement
date d'effet	[med:dateEffet](http://data.esante.gouv.fr/ansm/medicament/dateEffet)	xsd:date
1..1
Date de prise d'effet de l'évènement, qui peut être différente de sa date de notification/publication. C’est la date principale de l’événement, celle qui a un sens réglementaire.
date de notification	[med:dateNotification](http://data.esante.gouv.fr/ansm/medicament/dateNotification)	xsd:date
0..1
Date de notification réglementaire de l'évènement, qui peut être différente de sa date d'effet. Les dates de notifications ne sont pas toujours connues.
description	[med:description](http://data.esante.gouv.fr/ansm/medicament/description)	rdf:langString
0..1
Une description textuelle
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'événement
type d'évènement	[med:typeEvenement](http://data.esante.gouv.fr/ansm/medicament/typeEvenement)	[Type d'évènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeEvenement)
1..1
Le type de l'évènement : une autorisation, un changement de statut, etc.

Autorisation
http://data.esante.gouv.fr/ansm/medicament/Autorisation
Les Autorisations sont les [évènements](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement) principaux de la série d’évènements réglementaires d'une spécialité ; elles sont délivrées suite à une [procédure](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation_med:typeProcedure) d’un certain type. Le [régime de procédure courant d’une Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:typeProcedureCourante) peut être différent du type de procédure de son autorisation d’origine, dans le cas où un évènement de changement de type de procédure est intervenu.


Type de noeud : IRI
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Autorisation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Autorisation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
Properties from [Autorisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation)
type de procédure	[med:typeProcedure](http://data.esante.gouv.fr/ansm/medicament/typeProcedure)	[Type de procédure](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeProcedure)
0..1
Le type de procédure selon laquelle a été délivrée l'autorisation
Properties from [Evènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement)
concerne	[med:concerne](http://data.esante.gouv.fr/ansm/medicament/concerne)	[med:SpecialitePharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique) ou [med:Presentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..1
Référence à la Spécialité ou à la Présentation concernée par cet évènement
date d'effet	[med:dateEffet](http://data.esante.gouv.fr/ansm/medicament/dateEffet)	xsd:date
1..1
Date de prise d'effet de l'évènement, qui peut être différente de sa date de notification/publication. C’est la date principale de l’événement, celle qui a un sens réglementaire.
date de notification	[med:dateNotification](http://data.esante.gouv.fr/ansm/medicament/dateNotification)	xsd:date
0..1
Date de notification réglementaire de l'évènement, qui peut être différente de sa date d'effet. Les dates de notifications ne sont pas toujours connues.
description	[med:description](http://data.esante.gouv.fr/ansm/medicament/description)	rdf:langString
0..1
Une description textuelle
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'événement
type d'évènement	[med:typeEvenement](http://data.esante.gouv.fr/ansm/medicament/typeEvenement)	[Type d'évènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeEvenement)
1..1
Le type de l'évènement : une autorisation, un changement de statut, etc.

Cause de l'exception à la prescription en DC
http://data.esante.gouv.fr/ansm/medicament/ExceptionPrescriptionDC
Liste contrôlée des raisons pour lesquelles une spécialité n'est pas prescriptible en dénomination commune ("gaz médicinal", "plus de trois substances", etc.), utilisée par la propriété de [cause de l'exception à la prescription en DC des spécialités](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:causeExceptionPrescriptionDC)

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/ExceptionPrescriptionDC_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:ExceptionPrescriptionDC }
Nom de la propriété	URI	Valeur attendue	Card.	Description
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé

Cause de la non virtualisation
http://data.esante.gouv.fr/ansm/medicament/CauseDeNonVirtualisation
Liste contrôlée des raisons pour lesquelles une spécialité n'est pas virtualisable ("pas de principe actif", etc.), utilisée par la propriété de [cause de non virtualisation des spécialités](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:causeNonVirtualisation)

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/CauseDeNonVirtualisation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:CauseDeNonVirtualisation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
exemple	[skos:example](http://www.w3.org/2004/02/skos/core#example)	rdf:langString
0..*
Exemple de valeur
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé

Dosage de présentation
http://data.esante.gouv.fr/ansm/medicament/DosagePresentation
Les dosages en présentation donnent une [quantité](https://github.com/ansforge/smt-documentation/wiki/(#med:DosagePresentation_med:quantiteSubstance)) de [substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:substance) contenue dans un [élément de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation), exprimée dans une certaine [unité](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:unite) (“mg”, “mL”, “g”, etc.) ou éventuellement une plage de quantité ([inférieure](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:quantiteSubstanceInf) / [supérieure](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:quantiteSubstanceSup)). La quantité peut être exprimée par rapport :

à rien (“10 mg”)
à la [quantité totale dans la présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:quantitePresentation) (“10 mg dans 100 mL”)
à une [unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation_med:uniteDePresentation) (“10 mg dans une seringue”)

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Dosage_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:DosagePresentation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
libellé du dosage	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de ce dosage. Même si formellement le modèle n'a pas besoin d'un libellé pour le dosage, il est obligatoire pour l'affichage dans le SMT. Le libellé du dosage est caculé de façon automatique à partir de ses caractéristiques.
quantité de substance	[med:quantiteSubstance](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstance)	xsd:decimal
0..1
Quantité de la substance. Cet attribut est renseigné pour les dosages exacts (cas le plus fréquent), mais pas pour les dosages par intervalle, qui utilisent les bornes inférieures et supérieures.
quantité de substance - borne inférieure	[med:quantiteSubstanceInf](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstanceInf)	xsd:decimal
0..1
"Au moins cette quantité de substance..." : Borne inférieure d'un dosage exprimé par intervalle. Cet attribut n'est pas renseigné pour les dosages exacts.
quantité de substance - borne inférieure - unité	[med:uniteInf](http://data.esante.gouv.fr/ansm/medicament/uniteInf)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la borne inférieure d'un dosage par intervalle, normalisé dans la grammaire UCUM. Cet attribut n'est pas renseigné pour les dosages exacts.
quantité de substance - borne supérieure	[med:quantiteSubstanceSup](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstanceSup)	xsd:decimal
0..1
"Pas plus de cette quantité de substance..." : Borne supérieure d'un dosage exprimé par intervalle. Cet attribut n'est pas renseigné pour les dosages exacts.
quantité de substance - borne supérieure - unité	[med:uniteSup](http://data.esante.gouv.fr/ansm/medicament/uniteSup)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la borne supérieure d'un dosage par intervalle, normalisé dans la grammaire UCUM. Cet attribut n'est pas renseigné pour les dosages exacts.
quantité totale de la présentation	[med:quantitePresentation](http://data.esante.gouv.fr/ansm/medicament/quantitePresentation)	xsd:decimal
0..1
Quantité ou volume total dans la présentation. Cet attribut est renseigné pour les dosages des formes liquides ou semi-solides dans un contenant (par exemple 50 mg/20mL)
substance	[med:substance](http://data.esante.gouv.fr/ansm/medicament/substance)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..1
substance pour laquelle est exprimé ce dosage
unité de la quantité de substance	[med:unite](http://data.esante.gouv.fr/ansm/medicament/unite)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la quantité de substance normalisé dans la grammaire UCUM. Cet attribut est toujours renseigné pour les dosages exacts (cas le plus fréquent), mais pas pour les dosages par intervalle, qui utilisent les bornes inférieures et supérieures.
unité de la quantité totale de présentation	[med:uniteQuantitePresentation](http://data.esante.gouv.fr/ansm/medicament/uniteQuantitePresentation)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la quantité ou du volume total de la présentation, normalisé dans la grammaire UCUM. Cet attribut est présent seulement si on renseigne l'attribut de quantité totale dans la présentation.
unité de présentation	[med:uniteDePresentation](http://data.esante.gouv.fr/ansm/medicament/uniteDePresentation)	[Unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteDePresentation)
0..1
Unité de présentation pour l'expression de ce dosage. Cet attribut est renseigné pour les dosages exprimés par unité de dose (par exemple 50 mL/seringue, 50mg/bouffée)

Dosage en concentration
http://data.esante.gouv.fr/ansm/medicament/DosageConcentration
Les dosages en concentration donnent la [concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration_med:quantiteSubstance) de [substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration_med:substance), exprimée dans une certaine [unité](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration_med:unite) de concentration (comme “mg/mL”, “mg/g”, etc.), ou éventuellement une plage de concentration ([inférieure](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration_med:quantiteSubstanceInf) / [supérieure](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration_med:quantiteSubstanceSup)).


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Dosage_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:DosageConcentration }
Nom de la propriété	URI	Valeur attendue	Card.	Description
concentration de la substance	[med:quantiteSubstance](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstance)	xsd:decimal
1..1
Concentration de la substance. Cet attribut est renseigné pour les dosages exacts (cas le plus fréquent), mais pas pour les dosages par intervalle, qui utilisent les bornes inférieures et supérieures.
concentration de substance - borne inférieure	[med:quantiteSubstanceInf](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstanceInf)	xsd:decimal
0..1
"Au moins cette concentration de substance..." : Borne inférieure d'un dosage exprimé par intervalle. Cet attribut n'est pas renseigné pour les dosages exacts.
concentration de substance - borne inférieure - unité	[med:uniteInf](http://data.esante.gouv.fr/ansm/medicament/uniteInf)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la borne inférieure d'un dosage par intervalle, normalisé dans la grammaire UCUM. Cet attribut n'est pas renseigné pour les dosages exacts.
concentration de substance - borne supérieure	[med:quantiteSubstanceSup](http://data.esante.gouv.fr/ansm/medicament/quantiteSubstanceSup)	xsd:decimal
0..1
"Pas plus de cette concentration de substance..." : Borne supérieure d'un dosage exprimé par intervalle. Cet attribut n'est pas renseigné pour les dosages exacts.
concentration de substance - borne supérieure - unité	[med:uniteSup](http://data.esante.gouv.fr/ansm/medicament/uniteSup)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Code de l'unité de mesure de la borne supérieure d'un dosage par intervalle, normalisé dans la grammaire UCUM. Cet attribut n'est pas renseigné pour les dosages exacts.
exprimable en pourcent	[med:exprimableEnPourcent](http://data.esante.gouv.fr/ansm/medicament/exprimableEnPourcent)	xsd:boolean
0..1
Indique si ce dosage en concentration peut être exprimé en pourcent en plus de l'indication de concentration, par exemple "2,5% (25 mg/g)" plutôt que simplement "25 mg/g". Cela joue uniquement sur la façon de présenter ce dosage mais ce n'est pas une caractéristique formelle de celui-ci. L'expression d'un dosage concentration en pourcent peut être utilisé dans les libellés de prescription en DC et certain libellés de PhPIDs correspondant à des gaz médicinaux, des pommades, des collyres, etc.
libellé du dosage	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de ce dosage. Même si formellement le modèle n'a pas besoin d'un libellé pour le dosage, il est obligatoire pour l'affichage dans le SMT. Le libellé du dosage pourrait être caculé de façon automatique à partir de ses caractéristiques.
substance	[med:substance](http://data.esante.gouv.fr/ansm/medicament/substance)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..1
substance pour laquelle est exprimé ce dosage
unité de la concentration de la substance	[med:unite](http://data.esante.gouv.fr/ansm/medicament/unite)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
1..1
Code de l'unité de mesure de la concentration, normalisé dans la grammaire UCUM, exprimé soit en concentration par volume (par exemple mg/mL), par masse (par exemple mg/g) ou en débit (par exemple mg/24h)

Elément
http://data.esante.gouv.fr/ansm/medicament/Element
Une [spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique) se compose d’un ou plusieurs éléments (exemple "comprimé bleu", "gélule rouge", compartiment d’une poche). L'élément est la partie manufacturée d'une spécialité pharmaceutique, à laquelle est associée une composition qualitative et quantitative.

Les éléments sont identifiés par leur [numéro d’ordre séquentiel](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:identifiantElement) dans la spécialité. Ils sont associés à leur forme manufacturée (donnée sous [forme littérale](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:formeManufactureeLitterale) et sous forme de [référence à une liste contrôlée de formes](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element_med:formeManufacturee))



Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Element_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf med:Element }
Nom de la propriété	URI	Valeur attendue	Card.	Description
compose	[med:compose](http://data.esante.gouv.fr/ansm/medicament/compose)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
1..1
Spécialité dont cet élément fait partie
dosage concentration	[med:dosageConcentration](http://data.esante.gouv.fr/ansm/medicament/dosageConcentration)	[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
0..1
Dosage en concentration de cet élément. Le dosage en concentration ne dépend pas du volume du contenant et est donc indiqué sur l'élément, contrairement au dosage présentation. Un élément ne peut avoir qu'un seul dosage en concentration pour une substance donnée.
expression de dosage	[med:expressionDeDosage](http://data.esante.gouv.fr/ansm/medicament/expressionDeDosage)	[Expression de dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage)
1..*
Expression de dosage d'un substance dans cet élément de spécialité
forme manufacturée	[med:formeManufacturee](http://data.esante.gouv.fr/ansm/medicament/formeManufacturee)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
La forme manufacturée de cet élément, normalisée
forme manufacturée (littérale)	[med:formeManufactureeLitterale](http://data.esante.gouv.fr/ansm/medicament/formeManufactureeLitterale)	xsd:string
1..1
La forme manufacturée de cet élément, sous forme de chaine de caractères non normalisée
fraction thérapeutique	[med:fractionTherapeutique](http://data.esante.gouv.fr/ansm/medicament/fractionTherapeutique)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
0..*
Substance qui n'est pas directement "contenue dans la boite", mais qui est libérée par une des susbtance actives du médicament. Tous les éléments n'ont pas forcément de fraction thérapeutique indiquée.
identifiant de l'élément	[med:identifiantElement](http://data.esante.gouv.fr/ansm/medicament/identifiantElement)	xsd:string
1..1
Identifiant (séquentiel) de l'élément dans la spécialité
libellé de l'élémént	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'élément
se manifeste dans	[med:seManifesteDans](http://data.esante.gouv.fr/ansm/medicament/seManifesteDans)	[Elément Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation)
0..1
Référence à un élément d'une présentation dans lequel cet élément abstrait se manifeste.
substance active	[med:substanceActive](http://data.esante.gouv.fr/ansm/medicament/substanceActive)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance active dans l'élément, substance "contenue dans la boite" (qui n'est pas forcément identique à la substance dans laquelle est exprimée le dosage).
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance de cet élément dans laquelle est exprimée son dosage.

Elément Présentation
http://data.esante.gouv.fr/ansm/medicament/ElementPresentation
De la même façon qu'une [Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique) se décompose en [éléments de Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element), une [Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation) se décompose en éléments de Présentation. L'élément de Présentation représente les caractéristiques d'un élément de Spécialité donné dans cette présentation donnée. Le [type de contenant](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation_med:typeContenant) peut par exemple varier d'une présentation à l'autre, pour le même élément de Spécialité (solution buvable, tantôt en flacon, tantôt en ampoule).

Les éléments de présentation peuvent être classés dans des catégories de produits pharmaceutiques, soit :

Sur un [PhPID4](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation_med:classementSubstanceDosageForme) si la spécialité dispensée est virtualisable.
Sur un [PhPID1](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation_med:classementSubstance) si la spécialité est non-virtualisable.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/ElementPresentation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:ElementPresentation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
classement	[rdfs:subClassOf](http://www.w3.org/2000/01/rdf-schema#subClassOf)	IRI
2..2
Un élément présentation porte 2 informations de classement : il est toujours sous-classe de med:ElementPresentation mais également sous-classe de l'élément de spécialité correspondant. Les élément de présentations héritent de toutes les caractéristiques de l'élément de spécialité correspondant.
classement par substance	[med:classementSubstance](http://data.esante.gouv.fr/ansm/medicament/classementSubstance)	[PhPID1 : Produit pharmaceutique par substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance)
0..1
Classement de cet élément de présentation sur un PhPID1. Cet attribut est renseigné seulement pour les spécialités non virtualisables.
classement par substance, dosage et forme	[med:classementSubstanceDosageForme](http://data.esante.gouv.fr/ansm/medicament/classementSubstanceDosageForme)	[PhPID4 : Produit pharmaceutique par substance, dosage et forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme)
0..*
Classement de cet élément de présentation sur un PhPID4. Cet attribut est toujours renseigné, sauf dans le cas des spécialités non virtualisables, pour lesquelles c'est seulement le classement par substance qui est indiqué. Cet attribut peut être répété pour le cas où un même élément dans une présentation pourrait donner lieu à plusieurs formes administrables.
compose	[med:compose](http://data.esante.gouv.fr/ansm/medicament/compose)	[Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..1
Présentation dont fait partie cet élément Présentation
dosage présentation	[med:dosagePresentation](http://data.esante.gouv.fr/ansm/medicament/dosagePresentation)	[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
1..*
Dosage présentation possible pour cet élément dans cette présentation. En fonction des motifs de dosage, un élément peut se voir associer plusieurs dosages présentation possibles pour une substance donnée, par exemple "10 mg" ou "10 mg/comprimé". Ou encore "40 mg/0,4 mL" et "40 mg/seringue".
forme administrable	[med:formeAdministrable](http://data.esante.gouv.fr/ansm/medicament/formeAdministrable)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
0..*
Forme pharmaceutique administrable de cet élément
identifiant de l'élément	[med:identifiantElement](http://data.esante.gouv.fr/ansm/medicament/identifiantElement)	xsd:string
1..1
Identifiant (séquentiel) de l'élément dans la présentation
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'élément présentation
manifeste	[med:manifeste](http://data.esante.gouv.fr/ansm/medicament/manifeste)	[Elément](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element)
1..1
Référence à un Element de Spécialité dont cet élément de présentation est une manifestation concrète.
type de contenant	[med:typeContenant](http://data.esante.gouv.fr/ansm/medicament/typeContenant)	[Type de contenant](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeContenant)
1..1
Le conditionnement primaire qui contient le médicament, indépendemment de tous les éventuels dispositifs d'administration qui sont "autour".
type de contenant (littéral)	[med:typeContenantLitteral](http://data.esante.gouv.fr/ansm/medicament/typeContenantLitteral)	xsd:string
1..1
Le conditionnement primaire qui contient le médicament, indépendemment de tous les éventuels dispositifs d'administration qui sont "autour", sous forme de chaine de caractères non-normalisée.
type de dose	[med:typeDose](http://data.esante.gouv.fr/ansm/medicament/typeDose)	[med:TypeDose](http://data.esante.gouv.fr/ansm/medicament/TypeDose)
0..1
Indique le type de dose de cet élément dans la présentation : unidose ou multidose
unité de présentation	[med:uniteDePresentation](http://data.esante.gouv.fr/ansm/medicament/uniteDePresentation)	[Unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteDePresentation)
0..*
Unité de présentation de cet élément de présentation

Evènement
http://data.esante.gouv.fr/ansm/medicament/Evenement
Un événement réglementaire [concerne](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement_med:concerne) une [Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:Specialite) ou une [Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation) et est caractérisé par son [type d'événement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement_med:typeEvenement) et sa [date d'effet](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement_med:dateEffet).

Type de noeud : IRI
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Evenement_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf med:Evenement . FILTER(?this NOT IN (med:Autorisation, med:AccesDerogatoire, med:ChangementDeStatut)) }
Nom de la propriété	URI	Valeur attendue	Card.	Description
concerne	[med:concerne](http://data.esante.gouv.fr/ansm/medicament/concerne)	[med:SpecialitePharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique) ou [med:Presentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..1
Référence à la Spécialité ou à la Présentation concernée par cet évènement
date d'effet	[med:dateEffet](http://data.esante.gouv.fr/ansm/medicament/dateEffet)	xsd:date
1..1
Date de prise d'effet de l'évènement, qui peut être différente de sa date de notification/publication. C’est la date principale de l’événement, celle qui a un sens réglementaire.
date de notification	[med:dateNotification](http://data.esante.gouv.fr/ansm/medicament/dateNotification)	xsd:date
0..1
Date de notification réglementaire de l'évènement, qui peut être différente de sa date d'effet. Les dates de notifications ne sont pas toujours connues.
description	[med:description](http://data.esante.gouv.fr/ansm/medicament/description)	rdf:langString
0..1
Une description textuelle
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'événement
type d'évènement	[med:typeEvenement](http://data.esante.gouv.fr/ansm/medicament/typeEvenement)	[Type d'évènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeEvenement)
1..1
Le type de l'évènement : une autorisation, un changement de statut, etc.

Expression de dosage
http://data.esante.gouv.fr/ansm/medicament/ExpressionDeDosage
Une expression de dosage est la façon dont les données de dosage sont fournie dans les données source par l'ANSM, avant une structuration plus avancée. Cette expression de dosage va indiquer :

La [substance dont on donne le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage_med:substance) (qui est donc une substance qui sera liée au niveau de la spécialité et de l’élément comme [substance portant le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:substancePortantLeDosage)).
Si la substance dont on indique le dosage est une fraction thérapeutique, on indique la [substance active](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage_med:substanceActive) sous forme de laquelle cette substance est présente dans la spécialité (qui est donc une substance qui sera liée au niveau de la spécialité et de l’élément comme [substance active](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:substanceActive)).
Si la substance dont on indique le dosage est une substance active, on indique la/les éventuelles [fractions thérapeutiques](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage_med:fractionTherapeutique) de cette substance (qui seront donc des substances qui seront liées au niveau de la spécialité et de l’élément comme [fractions thérapeutiques](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:fractionTherapeutique))
L'[expression de la quantité de substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage_med:expressionQuantite) (“8 mg”), et la [référence](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExpressionDeDosage_med:referenceDosage) pour laquelle la quantité de substance est donnée (“pour 100 ml de solution buvable”, “pour une gélule”). Ces deux informations sont données en variante “brute” (non normalisée), et en variante normalisée, c’est-à-dire nettoyée ; typiquement l’expression de la quantité de substance répète la référence dosage, et quand c’est le cas, la référence dosage est supprimée de l’expression de la quantité (“6 g pour 100 ml de solution buvable” devient “6 g”).

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/ExpressionDeDosage_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:ExpressionDeDosage }
Nom de la propriété	URI	Valeur attendue	Card.	Description
expression quantité	[med:expressionQuantite](http://data.esante.gouv.fr/ansm/medicament/expressionQuantite)	xsd:string
1..1
expression de la quantité dans l'expression de dosage
expression quantité normalisée	[med:expressionQuantiteNormalisee](http://data.esante.gouv.fr/ansm/medicament/expressionQuantiteNormalisee)	xsd:string
1..1
expression de la quantité après étape de normalisation (suppression de la référence dosage redondante à la fin de l'expression de la quantité)
fraction thérapeutique	[med:fractionTherapeutique](http://data.esante.gouv.fr/ansm/medicament/fractionTherapeutique)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
0..*
Eventuelle fraction thérapeutique libérée par la substance dont on exprime le dosage
libellé de l'expression de dosage	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé de l'expression de dosage
référence dosage	[med:referenceDosage](http://data.esante.gouv.fr/ansm/medicament/referenceDosage)	xsd:string
1..1
Référence du dosage telle qu'exprimée dans les fichiers d'entrée. La cardinalité min est spécifiée à 1, cependant dans certains cas limites, la référence dosage peut ne pas renseignée.
référence dosage normalisée	[med:referenceDosageNormalisee](http://data.esante.gouv.fr/ansm/medicament/referenceDosageNormalisee)	xsd:string
1..1
référence du dosage après l'étape de normalisation
sous forme de	[med:substanceActive](http://data.esante.gouv.fr/ansm/medicament/substanceActive)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
0..1
Substance de laquelle dérive la substance dont on exprime le dosage. La cardinalité max est spécifiée à 1, cependant dans certains cas spécifiques, la substance qui porte le dosage pourra être présente sous forme de plus d'une substance dans la spécialité.
substance de référence	[med:substance](http://data.esante.gouv.fr/ansm/medicament/substance)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..1
substance pour laquelle ce dosage est donné

Forme
http://data.esante.gouv.fr/ansm/medicament/Forme
La forme pharmaceutique (également appelée "forme médicamenteuse" ou "forme galénique") correspond à la forme sous laquelle le médicament se présente (comprimé, gélule, sirop, collyre, crème, solution injectable, etc.). Elle est spécialement conçue pour la [voie d'administration](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie) à laquelle le médicament est destiné.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Forme_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Forme }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant (standard term ou "technique") de la forme
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé de la forme
équivalent EDQM	[skos:exactMatch](http://www.w3.org/2004/02/skos/core#exactMatch)	xsd:string
0..1
Identifiant de la forme équivalente dans le référentiel EDQM

Groupe générique
http://data.esante.gouv.fr/ansm/medicament/GroupeGenerique
Les groupes génériques regroupent les spécialités par des liens de différentes natures. Chaque groupe générique indique en général une [spécialité de référence](https://github.com/ansforge/smt-documentation/wiki/_new#med:GroupeGenerique_med:specialiteDeReference) (mais pas toujours, certains groupes n’ont aucune spécialité de référence), et donne les spécialités génériques [équivalentes](https://github.com/ansforge/smt-documentation/wiki/_new#med:GroupeGenerique_med:specialiteGenerique), les autres spécialités [substituables](https://github.com/ansforge/smt-documentation/wiki/_new#med:GroupeGenerique_med:specialiteSubstituable) et les spécialités [par équivalence posologique](https://github.com/ansforge/smt-documentation/wiki/_new#med:GroupeGenerique_med:specialiteParEquivalencePosologique).


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/GroupeGenerique_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:GroupeGenerique }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant du groupe générique
libellé du groupe	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	xsd:string
1..1
Libellé du groupe générique, par exemple "PRASUGREL (CHLORHYDRATE DE) équivalent à PRASUGREL 10 mg - PRASUGREL (BROMHYDRATE DE) équivalent à PRASUGREL 10 mg - PRASUGREL (BESILATE DE) équivalent à PRASUGREL 10 mg - EFIENT 10 mg, comprimé pelliculé"
spécialité de référence	[med:specialiteDeReference](http://data.esante.gouv.fr/ansm/medicament/specialiteDeReference)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Spécialité de référence (princeps) du groupe générique. Un groupe générique peut ne pas avoir de spécialité de référence, ou peut en avoir plusieurs.
spécialité générique	[med:specialiteGenerique](http://data.esante.gouv.fr/ansm/medicament/specialiteGenerique)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Spécialité générique à la spécialité de référence.
spécialité par équivalence posologique	[med:specialiteParEquivalencePosologique](http://data.esante.gouv.fr/ansm/medicament/specialiteParEquivalencePosologique)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Spécialité par équivalence posologique
spécialité substituable	[med:specialiteSubstituable](http://data.esante.gouv.fr/ansm/medicament/specialiteSubstituable)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Spécialité non générique mais substituable à la spécialité de référence.

Libellé historique
http://data.esante.gouv.fr/ansm/medicament/BlankNode_LabelWithDates
Cette entité capture un libellé associé à une date de début et une date de fin d'utilisation de ce libellé.

Type de noeud : BlankNode
Shape fermée
Nom de la propriété	URI	Valeur attendue	Card.	Description
jusqu'au	[med:dateFin](http://data.esante.gouv.fr/ansm/medicament/dateFin)	xsd:date
0..1
Date de fin de cette entrée d'historique
libellé	[skosxl:literalForm](http://www.w3.org/2008/05/skos-xl#literalForm)	rdf:langString
1..1
Chaine de caractère du libellé dans cette plage de date
à partir de	[med:dateDebut](http://data.esante.gouv.fr/ansm/medicament/dateDebut)	xsd:date
1..1
Date de début de cette entrée d'historique

Niveau de Prescriptibilité
http://data.esante.gouv.fr/ansm/medicament/NiveauPrescriptibilite
Liste des catégories de spécialités selon la possibilité de les prescrire en dénomination commune : non prescriptible, prescriptible avec nom de marque, prescriptible. Cette liste est utilisée par coder la [prescriptibilité en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:prescriptibiliteEnDC) des spécialités.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/NiveauPrescriptibilite_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:NiveauPrescriptibilite }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé

Niveau de Virtualisation
http://data.esante.gouv.fr/ansm/medicament/NiveauVirtualisation
Liste des différentes modalités selon lesquelles une spécialité peut se virtualiser : non virtualisable, virtualisable partiellement (en PhPID 1 seulement), virtualisable complètement (en PhPID 4). Cette liste est utilisée par coder le [niveau de virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:niveauDeVirtualisation) des spécialités.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/NiveauVirtualisation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:NiveauVirtualisation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé

Organisation
http://data.esante.gouv.fr/ansm/medicament/Organisation
Une organisation, typiquement un laboratoire pharmaceutique.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Organisation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Organisation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique de l'organisation, issu de la base ANSM
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	xsd:string
1..1
Nom de l'organisation, issu de la base ANSM
nom du pays	[med:nomPays](http://data.esante.gouv.fr/ansm/medicament/nomPays)	rdf:langString
1..1
Nom du pays de cette organisation

PhPID1 : Produit pharmaceutique par substance
http://data.esante.gouv.fr/ansm/medicament/PPhParSubstance
Produit pharmaceutique de niveau 1 (PhPID1) défini par les [substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance_med:substancePortantLeDosage).


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/PPhParSubstance_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:PPhParSubstance }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant du PhPID1
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé du PhPID1. Concaténation des noms des substances, séparés par un '+', par ordre alphabétique
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance définissant ce PhPID. La substance est soit une substance dans un référentiel EMA, soit une substance technique. Le PhPID regroupe les médicaments contenant les substances indiquées, et seulement ces substances. Il n'y a pas de restriction sur le nombre maximum de substances indiquées.

PhPID2 : Produit pharmaceutique par substance et dosage
http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceDosage
Produit pharmaceutique de niveau 2 (PhPID2) défini par les [substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage_med:substancePortantLeDosage) + les dosages [présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage_med:dosagePresentation) et [concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage_med:dosageConcentration) de ce produit. Le PhPID2 [précise](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage_med:precisePPhParSubstance) un PhPID1.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceDosage_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:PPhParSubstanceDosage }
Nom de la propriété	URI	Valeur attendue	Card.	Description
dosage concentration	[med:dosageConcentration](http://data.esante.gouv.fr/ansm/medicament/dosageConcentration)	[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
0..*
Dosage de concentration définissant ce PhPID. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
dosage présentation	[med:dosagePresentation](http://data.esante.gouv.fr/ansm/medicament/dosagePresentation)	[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
0..*
Dosage de présentation définissant ce PhPID. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant du PhPID2
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé du PhPID2. Concaténation des noms des substances, séparés par un '+', par ordre alphabétique, suivi de l'expression de dosage.
précise produit pharmaceutique par substance	[med:precisePPhParSubstance](http://data.esante.gouv.fr/ansm/medicament/precisePPhParSubstance)	[PhPID1 : Produit pharmaceutique par substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance)
1..1
Lien vers le PhPID1 que ce PHPID2 précise.
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance définissant ce PhPID. La substance est soit une substance dans un référentiel EMA, soit une substance technique. Le PhPID regroupe les médicaments contenant les substances indiquées, et seulement ces substances. Il n'y a pas de restriction sur le nombre maximum de substances indiquées.

PhPID3 : Produit pharmaceutique par substance et forme
http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceForme
Produit pharmaceutique de niveau 3 (PhPID3) défini par les [substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceForme_med:substancePortantLeDosage) + la [forme administrable](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:formeAdministrable) du produit. Le PhPID3 [précise](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage_med:precisePPhParSubstance) un PhPID1.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceForme_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:PPhParSubstanceForme }
Nom de la propriété	URI	Valeur attendue	Card.	Description
forme administrable	[med:formeAdministrable](http://data.esante.gouv.fr/ansm/medicament/formeAdministrable)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
Forme pharmaceutique administrable définissant ce PhPID. Il s'agit d'une forme pharmaceutique administrable, et non pas d'une forme manufacturée.
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant du PhPID3
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé du PhPID3. Concaténation des noms des substances, séparés par un '+', par ordre alphabétique, suivi du libellé de la forme pharmaceutique administrable.
précise produit pharmaceutique par substance	[med:precisePPhParSubstance](http://data.esante.gouv.fr/ansm/medicament/precisePPhParSubstance)	[PhPID1 : Produit pharmaceutique par substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstance)
1..1
Lien vers le PhPID1 que ce PHPID3 précise.
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance définissant ce PhPID. La substance est soit une substance dans un référentiel EMA, soit une substance technique. Le PhPID regroupe les médicaments contenant les substances indiquées, et seulement ces substances. Il n'y a pas de restriction sur le nombre maximum de substances indiquées.

PhPID4 : Produit pharmaceutique par substance, dosage et forme
http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceDosageForme
Produit pharmaceutique de niveau 4 (PhPID4) défini par les [substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:substancePortantLeDosage) + les dosages [présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:dosagePresentation) et [concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:dosageConcentration) de ce produit + la [forme administrable](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:formeAdministrable) de ce produit. Les PhPID4 [précisent](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme_med:precisePPhParSubstanceDosage) un PhPID2 et un PHPID3.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/PPhParSubstanceDosageForme_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:PPhParSubstanceDosageForme }
Nom de la propriété	URI	Valeur attendue	Card.	Description
dosage concentration	[med:dosageConcentration](http://data.esante.gouv.fr/ansm/medicament/dosageConcentration)	[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
0..*
Dosage de concentration définissant ce PhPID. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
dosage présentation	[med:dosagePresentation](http://data.esante.gouv.fr/ansm/medicament/dosagePresentation)	[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
0..*
Dosage de présentation définissant ce PhPID. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
forme administrable	[med:formeAdministrable](http://data.esante.gouv.fr/ansm/medicament/formeAdministrable)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
Forme pharmaceutique administrable définissant ce PhPID. Il s'agit d'une forme pharmaceutique administrable, et non pas d'une forme pharmaceutique manufacturée.
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant du PhPID4
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé du PhPID4. Concaténation des noms des substances, séparés par un '+', par ordre alphabétique, suivi de l'expression de dosage, suivi de la forme pharmaceutique administrable
précise produit pharmaceutique par substance et dosage	[med:precisePPhParSubstanceDosage](http://data.esante.gouv.fr/ansm/medicament/precisePPhParSubstanceDosage)	[PhPID2 : Produit pharmaceutique par substance et dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosage)
1..1
Lien vers le PhPID2 que ce PHPID4 précise.
précise produit pharmaceutique par substance et forme	[med:precisePPhParSubstanceForme](http://data.esante.gouv.fr/ansm/medicament/precisePPhParSubstanceForme)	[PhPID3 : Produit pharmaceutique par substance et forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceForme)
1..1
Lien vers le PhPID3 que ce PHPID4 précise.
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance définissant ce PhPID. La substance est soit une substance dans un référentiel EMA, soit une substance technique. Le PhPID regroupe les médicaments contenant les substances indiquées, et seulement ces substances. Il n'y a pas de restriction sur le nombre maximum de substances indiquées.

Prescription en dénomination commune
http://data.esante.gouv.fr/ansm/medicament/PrescriptionEnDC
Les prescriptions en DC sont définies par leurs caractéristiques formelles, comme les produits pharmaceutiques :

[Substances qui portent le dosage](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:substancePortantLeDosage) dans cette prescription.
Dosages [présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:dosagePresentation) et [concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:dosageConcentration) dans cette prescription.
Forme [manufacturée](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:formeManufacturee).
[Voie d’administration](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:voie).
[Unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:uniteDePresentation).
Les prescriptions en DC sont par ailleurs liées à/aux médicaments virtuels Medicabase dont elles sont dérivées, et au [PhPID4 correspondant](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC_med:classementSubstanceDosageForme) à cette prescription en DC.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/PrescriptionEnDC_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:PrescriptionEnDC }
Nom de la propriété	URI	Valeur attendue	Card.	Description
actif	[med:actif](http://data.esante.gouv.fr/ansm/medicament/actif)	xsd:boolean
1..1
Booléen indiquant si ce libellé est actif.
classement par substance, dosage et forme	[med:classementSubstanceDosageForme](http://data.esante.gouv.fr/ansm/medicament/classementSubstanceDosageForme)	[PhPID4 : Produit pharmaceutique par substance, dosage et forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:PPhParSubstanceDosageForme)
1..1
Lien vers un PhPID4 dans lequel est classé ce libellé de prescription. Ce lien est obligatoire, tous les libellés de prescription en DC doivent être classés dans un PhPID4.
date de début de validité	[med:dateDebut](http://data.esante.gouv.fr/ansm/medicament/dateDebut)	xsd:date
0..1
Date de début de validité de ce libellé de prescription
date de fin de validité	[med:dateFin](http://data.esante.gouv.fr/ansm/medicament/dateFin)	xsd:date
0..1
Date de fin de validité de ce libellé de prescription
dosage concentration	[med:dosageConcentration](http://data.esante.gouv.fr/ansm/medicament/dosageConcentration)	[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
0..6
Dosage de présentation définissant ce libellé de prescription. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
dosage présentation	[med:dosagePresentation](http://data.esante.gouv.fr/ansm/medicament/dosagePresentation)	[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
0..6
Dosage de présentation définissant ce libellé de prescription. En fonction des motifs de dosage, les dosages présentation et concentration peuvent être présents ou omis. Au moins un dosage (présentation ou concentration) doit être indiqué.
forme manufacturée	[med:formeManufacturee](http://data.esante.gouv.fr/ansm/medicament/formeManufacturee)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
Forme pharmaceutique manufacturée définissant ce libellé de prescription. Il s'agit d'une forme manufacturée, par opposition à la forme administrable qui définit les PhPID. La forme pharmaceutique administrable peut être déduite de la forme pharmaceutique manufacturée et de la voie (1 forme pharmaceutique manufacturée + 1 voie = 1 forme pharmaceutique administrable)
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant de la prescription en DC
libellé de prescription	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé normalisé de prescription. Concaténation des noms des substances, séparés par un '+', par ordre alphabétique, suivi de l'expression de dosage, suivi de la forme pharmaceutique manufacturée, suivi de la voie d'administration.
médicament virtuel	[med:medicamentVirtuel](http://data.esante.gouv.fr/ansm/medicament/medicamentVirtuel)	IRI
1..*
Lien vers le (ou les) médicament virtuel servant de base à la définition de ce libellé de prescription. Ce lien est obligatoire, tous les libellés de prescription en DC doivent s'appuyer sur un médicament virtuel. Dans certain cas une prescription en DC pourra correspondre à plusieurs médicaments virtuels (cas du Prasugrel)
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..3
Substance définissant ce libellé de prescription. Une prescription en DC peut indiquer 3 substances au maximum.
unité de présentation	[med:uniteDePresentation](http://data.esante.gouv.fr/ansm/medicament/uniteDePresentation)	[Unité de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteDePresentation)
1..1
L'unité de présentation définissant ce libellé de prescription. L'unité de présentation peut être répétée sur le dosage présentation en fonction des motifs d'expression de dosage.
voie d'administration	[med:voie](http://data.esante.gouv.fr/ansm/medicament/voie)	[Voie (d'administration)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie)
1..1
La voie d'administration définissant ce libellé de prescription

Présentation
http://data.esante.gouv.fr/ansm/medicament/Presentation
Une présentation est identifiée par son code [CIP13](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:CIP13). Elle est [liée à la spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:presente) présentée et à l’UCD [contenue dans la présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:contientUniteDeDispensation). Conceptuellement, la présentation “[hérite](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_rdfs:subClassOf)” de toutes les caractéristiques de la spécialité dispensée (substances, type de conditionnement, forme manufacturée). La présentation peut être [prescriptible](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:prescriptibleComme) dans une ou plusieurs définitions de prescriptions en dénomination commune, si la spécialité dispensée est prescriptible en DC.

Une présentation porte également l’[historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:libelle) de tous ses noms.

La [forme manufacturée](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:formeManufacturee) ainsi que les [voies d’administration possibles](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation_med:voie) sont indiquées sur les présentations. La forme peut être plus spécifique que la forme indiquée au niveau de la spécialité, par exemple "solution" sur la spécialité, et "solution en ampoule" ou "solution en flacon" sur des présentations.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Presentation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Presentation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
CIP13	[med:CIP13](http://data.esante.gouv.fr/ansm/medicament/CIP13)	xsd:string
1..1
Code CIP13 (code principal)
CIP7	[med:CIP7](http://data.esante.gouv.fr/ansm/medicament/CIP7)	xsd:string
0..1
Code CIP7. Il n'est pas toujours présent, c'est un identifiant historique.
classement	[rdfs:subClassOf](http://www.w3.org/2000/01/rdf-schema#subClassOf)	IRI
2..2
Une Présentation porte 2 informations de classement : elle est toujours sous-classe de med:Présentation, mais également sous-classe de la Spécialité qu'elle dispense. Les Présentations héritent de toutes les caractéristiques de leur Spécialité.
concernée par	[med:concernePar](http://data.esante.gouv.fr/ansm/medicament/concernePar)	[Evènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement)
0..*
Référence à un évènement qui concerne cette présentation (typiquement début ou fin de commercialisation).
contient unité de dispensation	[med:contientUniteDeDispensation](http://data.esante.gouv.fr/ansm/medicament/contientUniteDeDispensation)	[Unité commune de dispensation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation)
1..1
Référence à l'UCD contenue dans cette présentation. Une présentation ne peut contenir qu'une seule UCD.
dispositif	[med:typeDispositif](http://data.esante.gouv.fr/ansm/medicament/typeDispositif)	xsd:string
0..*
Type de dispositif d'administration dans cette présentation (exemple : "cuillère-mesure"). Il peut y avoir plusieurs dispositifs. Ce champs n'a pas été renseigné de façon systématique.
dosage concentration	[med:dosageConcentration](http://data.esante.gouv.fr/ansm/medicament/dosageConcentration)	[Dosage en concentration](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosageConcentration)
0..*
Dosage en concentration possible pour cet UCD Une même UCD ne peut posséder qu'un seul dosage concentration pour la même substance de référence
dosage présentation	[med:dosagePresentation](http://data.esante.gouv.fr/ansm/medicament/dosagePresentation)	[Dosage de présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:DosagePresentation)
0..*
Dosage de présentation possible pour cet UCD. Une même UCD peut posséder plusieurs dosage présentation possible pour la même substance de référence.
forme manufacturée	[med:formeManufacturee](http://data.esante.gouv.fr/ansm/medicament/formeManufacturee)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
La forme manufacturée de cette présentation. La forme indiquée à ce niveau peut être plus spécifique que celle indiquée au niveau de la spécialité. Par exemple "solution" sur la spécialité, et "solution en ampoule" ou "solution en flacon" sur les présentations.
libellé court	[skos:altLabel](http://www.w3.org/2004/02/skos/core#altLabel)	rdf:langString
1..1
Libellé dcourt principal. Le dernier libellé court dans l'historique des libellés sera pris comme valeur.
libellé court historisé	[med:libelleCourt](http://data.esante.gouv.fr/ansm/medicament/libelleCourt)	[Libellé historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:BlankNode_LabelWithDates)
1..*
Référence à un libellé court historisé de cette présentation. Chaque libellé historisé porte une date de début, éventuellement une date de fin, et la valeur du libellé.
libellé de la présentation	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé d'affichage principal. Le dernier libellé long dans l'historique des libellés sera pris comme libellé d'affichage principal.
libellé long historisé	[med:libelle](http://data.esante.gouv.fr/ansm/medicament/libelle)	[Libellé historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:BlankNode_LabelWithDates)
1..*
Référence à un libellé long historisé de cette présentation. Chaque libellé historisé porte une date de début, éventuellement une date de fin, et la valeur du libellé.
nombre d'unités de dispensation	[med:nombreUniteDeDispensation](http://data.esante.gouv.fr/ansm/medicament/nombreUniteDeDispensation)	xsd:integer
1..1
Donne le nombre d'unité de dispensation dans la présentation
prescriptible comme	[med:prescriptibleComme](http://data.esante.gouv.fr/ansm/medicament/prescriptibleComme)	[Prescription en dénomination commune](https://github.com/ansforge/smt-documentation/wiki/_new#med:PrescriptionEnDC)
0..*
Référence à une prescription en dénomination commune à laquelle cette présentation peut correspondre. Une présentation peut correspondre à plusieurs prescription en DC. Cette référence n'est pas renseignée pour les spécialités non virtualisables ou les spécialités virtualisables mais faisant exception à la prescription en DC.
présente la spécialité	[med:presente](http://data.esante.gouv.fr/ansm/medicament/presente)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
1..1
Référence à la spécialité pharmaceutique présentée dans cette présentation. Cet attribut est obligatoire et unique.
quantité du conditionnement primaire	[med:quantiteConditionnement](http://data.esante.gouv.fr/ansm/medicament/quantiteConditionnement)	xsd:decimal
0..1
Donne le volume, le poids, le nombre de doses ou la quantité de radioactivité contenue dans la présentation. L'unité est donnée dans un autre attribut.
se compose de ou des éléments	[med:seComposeDe](http://data.esante.gouv.fr/ansm/medicament/seComposeDe)	[Elément Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation)
0..*
Element de présentation contenu dans cette présentation
unité de la quantité du conditionnement primaire	[med:uniteQuantiteConditionnement](http://data.esante.gouv.fr/ansm/medicament/uniteQuantiteConditionnement)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
0..1
Donne l'unité de la quantité du conditionnement primaire.
voie d'administration	[med:voie](http://data.esante.gouv.fr/ansm/medicament/voie)	[Voie (d'administration)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie)
1..*
La voie d'administration de cette présentation.

Spécialité pharmaceutique
http://data.esante.gouv.fr/ansm/medicament/SpecialitePharmaceutique
Une spécialité pharmaceutique est identifiée par son [code CIS](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:CIS) (code identifiant de spécialité). Elle porte des informations descriptives, comme son code ATC ou ses dates de validité. La classification ATC d’une Spécialité est indiquée dans 3 attributs :

L'attribut [classificationATC](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:classificationATC) donne une référence à l’entrée actuelle de la classification ATC sur laquelle est classée cette Spécialité;
L’attribut [codeATC](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:codeATC) donne le code de l’entrée ATC actuelle; c’est un complément à la référence à l’entrée de la classification ATC, permettant de voir le code, qui est porteur d’informations;
L’attribut [libelleATC](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:libelleATC) donne le libellé de la classification ATC sur laquelle est classée cette Spécialité, tel que fourni dans les données sources. En fonction des évolutions de la classification ATC, ce libellé peut ne pas être identique au libellé de classification ATC sur laquelle est classée cette Spécialité.
Chaque spécialité est catégorisée selon 2 axes : son [niveau de virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:niveauDeVirtualisation) (virtualisable, non-virtualisable, virtualisable partiellement en PhPID 1), et sa [prescriptibilité en dénomination commune](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:prescriptibiliteEnDC) : prescriptible, non-prescriptible et prescriptible avec nom de marque. Le cas échéant la [cause de la non-virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:causeNonVirtualisation) et la [cause de l’exception à la prescription en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:causeExceptionPrescriptionDC) sont indiquées.

La [forme manufacturée de la Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:formeManufacturee) est indiquée. Cette forme peut être plus générique que la forme indiquée au niveau de chaque présentation de la spécialité, par exemple "solution" sur la spécialité, et "solution en ampoule" ou "solution en flacon" sur des présentations. A de rares exceptions, une seule forme manufacturée est indiquée.

La [voie d’administration de la Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:voie) est également indiquée. Une spécialité est liée aux [UCD](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation) qui dispensent cette spécialité et aux [présentations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation) qui contiennent cette spécialité. Elle se [décompose](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:seComposeDe) également en [Eléments](med:Element) contenus dans la spécialité (par exemple une poudre et un solvant). Une spécialité porte également l’[historique de tous ses noms](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:libelle). Le [titulaire courant de la spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:titulaireCourant) est indiqué. Ce titulaire peut évoluer dans le temps, mais seul le titulaire courant est indiqué.

D’autres caractéristiques de la spécialité liées à son AMM et à son statut courant sont décrites dans la partie “[Autorisations](https://github.com/ansforge/smt-documentation/wiki/_new#med:Autorisation)”. Se reporter également à la section sur les dosages pour la description qualitative et quantitative de la spécialité.



Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/SpecialitePharmaceutique_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf med:SpecialitePharmaceutique }
Nom de la propriété	URI	Valeur attendue	Card.	Description
a pour présentation	[med:aPourPresentation](http://data.esante.gouv.fr/ansm/medicament/aPourPresentation)	[Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..*
Référence à une présentation qui présente cette spécialité. Une Spécialité peut être présentée dans plusieurs présentations. Une Spécialité est présente dans au moins une présentation à partir du moment où elle a été commercialisée.
a pour unité de dispensation	[med:aPourUniteDeDispensation](http://data.esante.gouv.fr/ansm/medicament/aPourUniteDeDispensation)	[Unité commune de dispensation](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation)
1..*
Référence à une UCD qui dispense cette spécialité. Une Spécialité peut être dispensée dans plusieurs UCD. Une Spécialité peut être dispensée dans plusieurs UCD. Elle est dispensée dans au moins une UCD.
actif	[med:actif](http://data.esante.gouv.fr/ansm/medicament/actif)	xsd:boolean
0..1
Indique si cette spécialité est actuellement active (oui/non)
cause de l'exception à la prescription en DC	[med:causeExceptionPrescriptionDC](http://data.esante.gouv.fr/ansm/medicament/causeExceptionPrescriptionDC)	[Cause de l'exception à la prescription en DC](https://github.com/ansforge/smt-documentation/wiki/_new#med:ExceptionPrescriptionDC)
0..*
Indique la cause de l'exception à la prescription en DC (homéopathie, phytothérapie, gaz médicinal, etc.). Cet attribut est obligatoire si la prescriptibilité en DC est "non prescriptible". il peut être répété.
cause de la non virtualisation	[med:causeNonVirtualisation](http://data.esante.gouv.fr/ansm/medicament/causeNonVirtualisation)	[Cause de la non virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:CauseDeNonVirtualisation)
0..*
Indique la cause de non virtualisation de cette spécialité (pas de principe actif, plusieurs éléments de forme, etc.). Cet attribut est obligatoire si le niveau de virtualisation de la spécialité est "non virtualisable". Il peut être répété.
CIS	[med:CIS](http://data.esante.gouv.fr/ansm/medicament/CIS)	xsd:string
1..1
Code CIS (code principal identifiant de la spécialité)
classification ATC	[med:classificationATC](http://data.esante.gouv.fr/ansm/medicament/classificationATC)	IRI
0..1
Référence à un élément de la classification ATC de cette spécialité. Cet attribut n'est pas historisé et contient la dernière valeur en date du code ATC. Les évolutions de l’ATC elle-même sont historisées dans le référentiel ATC. Pour certaines spécialités archivées, il est possible que la référence à l'ATC ne soit pas présente dans le cas où ce code aurait disparu avant l'ATC 2022. Après 2022 l'ATC est cumulative et mêmes les codes dépréciés restent présents.
code ATC	[med:codeATC](http://data.esante.gouv.fr/ansm/medicament/codeATC)	xsd:string
1..1
Code ATC sous forme littérale (par exemple “G04CA01”). Le code est explicitement répété en plus de la référence à l'URI principalement pour des questions d'affichage car le simple libellé de la catégorie est ambigü.
concernée par	[med:concernePar](http://data.esante.gouv.fr/ansm/medicament/concernePar)	[Evènement](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement)
0..*
Référence à un évènement qui concerne cette spécialité (autorisation, changement de statut, changement de procédure, etc.)
date de fin	[med:dateFin](http://data.esante.gouv.fr/ansm/medicament/dateFin)	xsd:date
0..1
Date à laquelle la spécialité n'est plus active.
date de première AMM	[med:dateDebut](http://data.esante.gouv.fr/ansm/medicament/dateDebut)	xsd:date
1..1
Date de la (première) AMM ou de la première autorisation de cette spécialité.
forme manufacturée	[med:formeManufacturee](http://data.esante.gouv.fr/ansm/medicament/formeManufacturee)	[Forme](https://github.com/ansforge/smt-documentation/wiki/_new#med:Forme)
1..1
La forme manufacturée de cette spécialité. La forme indiquée à ce niveau peut être plus générique que celle indiquée au niveau des présentations. Par exemple "solution" sur la spécialité, et "solution en ampoule" ou "solution en flacon" sur les présentations. Dans de rares exception 2 formes sont indiquées.
fraction thérapeutique	[med:fractionTherapeutique](http://data.esante.gouv.fr/ansm/medicament/fractionTherapeutique)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
0..*
Substance qui n'est pas directement "contenue dans la boite", mais qui est libérée par une des susbtance actives du médicament. Toutes les spécialités n'ont pas forcément de fraction thérapeutique indiquée.
libellé ATC (données source)	[med:libelleATC](http://data.esante.gouv.fr/ansm/medicament/libelleATC)	rdf:langString
1..1
Le libellé de la classification ATC donné à cette spécialité dans les données source. En cas d'évolution de la classification ATC, ce libellé pourrait être différent du libellé de la classification ATC actuelle, et est conservé pour cette raison
libellé de la spécialité	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Nom de spécialité
libellé historisé	[med:libelle](http://data.esante.gouv.fr/ansm/medicament/libelle)	[Libellé historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:BlankNode_LabelWithDates)
1..*
Référence à un libellé historisé. Chaque libellé historisé porte une date de début, éventuellement une date de fin, et la valeur du libellé.
niveau de virtualisation	[med:niveauDeVirtualisation](http://data.esante.gouv.fr/ansm/medicament/niveauDeVirtualisation)	[Niveau de Virtualisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:NiveauVirtualisation)
1..1
Indique a quel degré la spécialité peut être virtualisable : non virtualisable, virtualisable partiellement (en PhPID 1 seulement), virtualisable complètement (en PhPID 4).
prescriptibilité en DC	[med:prescriptibiliteEnDC](http://data.esante.gouv.fr/ansm/medicament/prescriptibiliteEnDC)	[Niveau de Prescriptibilité](https://github.com/ansforge/smt-documentation/wiki/_new#med:NiveauPrescriptibilite)
1..1
Indique a quel degré la spécialité est prescriptible en DC : prescriptible, non-prescriptible, prescriptible avec nom de marque.
se compose de ou des éléments	[med:seComposeDe](http://data.esante.gouv.fr/ansm/medicament/seComposeDe)	[Elément](https://github.com/ansforge/smt-documentation/wiki/_new#med:Element)
0..*
Référence à un ou plusieurs éléments dans cette spécialité
statut courant	[med:statutCourant](http://data.esante.gouv.fr/ansm/medicament/statutCourant)	[Statut de Spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:StatutSpecialite)
1..1
Le statut courant de la spécialité. Le statut peut évoluer au fil des évènements réglementaires qui concernent la spécialité. Cet attribut capture seulement le dernier statut de la spécialité.
substance active	[med:substanceActive](http://data.esante.gouv.fr/ansm/medicament/substanceActive)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance active dans la spécialité, substance "contenue dans la boite" (qui n'est pas forcément identique à la substance dans laquelle est exprimée le dosage). En principe toutes les spécialités ont au moins une substance active, mais des exceptions rares existent (les témoins de prick tests) où aucune substance active n'est répertoriée.
substance qui porte le dosage	[med:substancePortantLeDosage](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosage)	[Substance](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance)
1..*
Substance de cette spécialité dans laquelle est exprimée son dosage.
substance qui porte le dosage connue	[med:substancePortantLeDosageConnue](http://data.esante.gouv.fr/ansm/medicament/substancePortantLeDosageConnue)	xsd:boolean
1..1
Indique si la substance portant le dosage est connue pour cette spécialité
titulaire courant	[med:titulaireCourant](http://data.esante.gouv.fr/ansm/medicament/titulaireCourant)	[Organisation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Organisation)
1..2
Le titulaire est le détenteur de l'autorisation. Le plus souvent, il s'agit d'un laboratoire pharmaceutique. Cette propriété donne le titulaire courant de la spécialité, qui peut changer dans le temps. Dans le passé, il est possible qu'une spécialité ait eu des co-titulaires, dans ce cas cette propriété est renseignée deux fois.
type de procédure courante	[med:typeProcedureCourante](http://data.esante.gouv.fr/ansm/medicament/typeProcedureCourante)	[Type de procédure](https://github.com/ansforge/smt-documentation/wiki/_new#med:TypeProcedure)
1..1
Le régime de procédure courant de la spécialité. Le régime de procédure courant peut être différant du type de procédure de l'autorisation d'origine de la spécialité, dans les cas où un évènement à changé le type de procédure de la spécialité.
voie d'administration	[med:voie](http://data.esante.gouv.fr/ansm/medicament/voie)	[Voie (d'administration)](https://github.com/ansforge/smt-documentation/wiki/_new#med:Voie)
1..*
Une voie d'administration de cette spécialité

Statut de Spécialité
http://data.esante.gouv.fr/ansm/medicament/StatutSpecialite
Le statut est l'état de l'autorisation de la spécialité pharmaceutique : actif, archivé, suspendu, retiré... Cette liste est utilisée pour coder le [statut courant d'une spécialité](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:statutCourant).

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/StatutSpecialite_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:StatutSpecialite }
Nom de la propriété	URI	Valeur attendue	Card.	Description
date de création	[dct:created](http://purl.org/dc/terms/created)	xsd:date
0..1
Date de création de cette valeur dans la liste
date de dernière modification	[dct:modified](http://purl.org/dc/terms/modified)	xsd:date
0..1
Date de dernière modification de cette valeur dans la liste
définition	[skos:definition](http://www.w3.org/2004/02/skos/core#definition)	rdf:langString
0..1
Définition
déprécié oui/non	[owl:deprecated](http://www.w3.org/2002/07/owl#deprecated)	xsd:boolean
0..1
Déprécié
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Nom du statut

Substance
http://data.esante.gouv.fr/ansm/medicament/Substance
Les substances sont identifiées par un [identifiant interne ANSM](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance_dct:identifier). Elles peuvent être associées à un [code SMS](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance_med:codeSMS) quand un équivalent existe. Au moins un [libellé](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance_rdfs:label) en français est donné à la substance, avec potentiellement plusieurs [synonymes](https://github.com/ansforge/smt-documentation/wiki/_new#med:Substance_skos:altLabel:).

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Substance_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Substance }
Nom de la propriété	URI	Valeur attendue	Card.	Description
code SMS	[med:codeSMS](http://data.esante.gouv.fr/ansm/medicament/codeSMS)	xsd:string
0..1
Code SMS correspondant de la substance. Toutes les substances n'ont pas d'équivalent SMS, ce code n'est pas obligatoirement présent.
date de création	[dct:created](http://purl.org/dc/terms/created)	xsd:date
1..1
Date de création de la substance dans le système
fraction thérapeutique dans	[med:estFractionTherapeutiqueDans](http://data.esante.gouv.fr/ansm/medicament/estFractionTherapeutiqueDans)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Référence à une spécialité dans laquelle cette substance est une fraction thérapeutique. Propriété inverse de "fractionTherapeutique" pour les spécialités.
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique de la substance, issu des bases ANSM
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé préférentiel de la substance qui est utilisé dans les PhPID du référentiel du médicament
substance active dans	[med:estSubstanceActiveDans](http://data.esante.gouv.fr/ansm/medicament/estSubstanceActiveDans)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
0..*
Référence à une spécialité dans laquelle cette substance est une substance active. Propriété inverse de "substanceActive" pour les spécialités.
synonyme	[skos:altLabel](http://www.w3.org/2004/02/skos/core#altLabel)	rdf:langString
0..*
Libellé synonyme de cette substance
équivalent SMS	[skos:exactMatch](http://www.w3.org/2004/02/skos/core#exactMatch)	IRI
0..1
Identifiant de substance équivalente dans le référentiel SMS

Type d'évènement
http://data.esante.gouv.fr/ansm/medicament/TypeEvenement
Liste de toutes les catégories d'[événements](https://github.com/ansforge/smt-documentation/wiki/_new#med:Evenement) que peut décrire le référentiel du médicament, aussi bien sur les spécialités que sur les présentations.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/TypeEvenement_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf/rdfs:subClassOf med:TypeEvenement }
Nom de la propriété	URI	Valeur attendue	Card.	Description
date de création	[dct:created](http://purl.org/dc/terms/created)	xsd:date
0..1
Date de création de cette valeur dans la liste
date de dernière modification	[dct:modified](http://purl.org/dc/terms/modified)	xsd:date
0..1
Date de dernière modification de cette valeur dans la liste
définition	[skos:definition](http://www.w3.org/2004/02/skos/core#definition)	rdf:langString
0..1
Définition
déprécié oui/non	[owl:deprecated](http://www.w3.org/2002/07/owl#deprecated)	xsd:boolean
0..1
Déprécié
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Nom du type d'évènement

Type de contenant
http://data.esante.gouv.fr/ansm/medicament/TypeContenant
Liste contrôlée des types de contenant, utilisée pour coder le [conditionnement primaire](https://github.com/ansforge/smt-documentation/wiki/_new#med:ElementPresentation_med:typeContenant) des éléments de présentation.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Conditionnement_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:TypeContenant }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant (standard term ou "technique") du conditionnement
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé

Type de procédure
http://data.esante.gouv.fr/ansm/medicament/TypeProcedure
Liste de toutes les catégories de procédures que peut décrire le référentiel du médicament sur les spécialités pharmaceutiques. Cette liste est utilisée pour code le [type de procédure courante](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique_med:typeProcedureCourante) d'une spécialité.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/TypeProcedure_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:TypeProcedure }
Nom de la propriété	URI	Valeur attendue	Card.	Description
date de création	[dct:created](http://purl.org/dc/terms/created)	xsd:date
0..1
Date de création de cette valeur dans la liste
date de dernière modification	[dct:modified](http://purl.org/dc/terms/modified)	xsd:date
0..1
Date de dernière modification de cette valeur dans la liste
définition	[skos:definition](http://www.w3.org/2004/02/skos/core#definition)	rdf:langString
0..1
Définition
déprécié oui/non	[owl:deprecated](http://www.w3.org/2002/07/owl#deprecated)	xsd:boolean
0..1
Déprécié
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant technique
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Nom du type de procédure

Unité
http://data.esante.gouv.fr/ansm/medicament/Unite
Unité de mesure d'un dosage.

Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Unite_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Unite }
Nom de la propriété	URI	Valeur attendue	Card.	Description
code UCUM	[med:codeUcum](http://data.esante.gouv.fr/ansm/medicament/codeUcum)	[cdt:ucumunit](https://w3id.org/cdt/ucumunit)
1..1
Code de cette unité de mesure normalisé dans la grammaire UCUM.
correspondance QUDT	[skos:exactMatch](http://www.w3.org/2004/02/skos/core#exactMatch)	IRI
0..1
Correspondance avec l'URI de l'unité dans le vocabulaire des unités QUDT (https://www.qudt.org/doc/DOC_VOCAB-UNITS.html) Ce lien est purement informatif.
libellé de l'unité	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
libellé
multiplicateur pourcent	[med:multiplicateurPourcent](http://data.esante.gouv.fr/ansm/medicament/multiplicateurPourcent)	xsd:decimal
0..1
Multiplicateur à utiliser pour convertir une quantité exprimée avec cette unité en pourcentage. Par exemple sur l'unité "mg/g", le multiplicateur pourcent est 0,1.

Unité commune de dispensation
http://data.esante.gouv.fr/ansm/medicament/UniteCommuneDeDispensation
Une Unité Commune de dispensation est identifiée par son code [UCD13](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation_med:codeUCD13). Elle est liée d’une part [à sa spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation_med:uniteDeDispensationDe) (une et une seule) et d’autre part [aux présentations](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation_med:presenteDans) dans lesquelles elle se retrouve (une UCD peut se retrouver dans plusieurs présentations). L’UCD porte l’[historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:UniteCommuneDeDispensation_med:libelle) de tous ses noms.


Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/UCD_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:UniteCommuneDeDispensation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
libellé de l'UCD	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..1
Libellé d'affichage principal. Le dernier libellé dans l'historique des libellés sera pris comme libellé d'affichage principal.
libellé historisé	[med:libelle](http://data.esante.gouv.fr/ansm/medicament/libelle)	[Libellé historique](https://github.com/ansforge/smt-documentation/wiki/_new#med:BlankNode_LabelWithDates)
1..*
Référence à un libellé historisé de l'UCD. Chaque libellé historisé porte une date de début, éventuellement une date de fin, et la valeur du libellé.
présentée dans	[med:presenteDans](http://data.esante.gouv.fr/ansm/medicament/presenteDans)	[Présentation](https://github.com/ansforge/smt-documentation/wiki/_new#med:Presentation)
1..*
Référence à une présentation qui contient cette UCD. Plusieurs présentations peuvent contenir la même UCD.
UCD 13	[med:codeUCD13](http://data.esante.gouv.fr/ansm/medicament/codeUCD13)	xsd:string
1..1
Code UCD13 (code principal)
UCD 7	[med:codeUCD7](http://data.esante.gouv.fr/ansm/medicament/codeUCD7)	xsd:string
1..1
Code UCD7
unité de dispensation de	[med:uniteDeDispensationDe](http://data.esante.gouv.fr/ansm/medicament/uniteDeDispensationDe)	[Spécialité pharmaceutique](https://github.com/ansforge/smt-documentation/wiki/_new#med:SpecialitePharmaceutique)
1..1
Référence à la spécialité pharmaceutique dispensée par cette UCD. Cet attribut est obligatoire et unique.

Unité de présentation
http://data.esante.gouv.fr/ansm/medicament/UniteDePresentation
Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/UniteDePresentation_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:UniteDePresentation }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant (standard term ou "technique") de l'unité de présentation
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé de l'unité de présentation

Voie (d'administration)
http://data.esante.gouv.fr/ansm/medicament/Voie
Type de noeud : IRI
Shape fermée
Structure d'identifiant : ^http://data.esante.gouv.fr/ansm/medicament/Voie_.*$
S'applique à :
PREFIX med: <http://data.esante.gouv.fr/ansm/medicament/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?this WHERE { ?this rdfs:subClassOf+ med:Voie }
Nom de la propriété	URI	Valeur attendue	Card.	Description
identifiant	[dct:identifier](http://purl.org/dc/terms/identifier)	xsd:string
1..1
Identifiant (standard term ou "technique") de la voie
libellé	[rdfs:label](http://www.w3.org/2000/01/rdf-schema#label)	rdf:langString
1..*
Libellé de la voie
équivalent RMS	[skos:exactMatch](http://www.w3.org/2004/02/skos/core#exactMatch)	xsd:string
0..1
Identifiant de la voie équivalente dans le référentiel RMS