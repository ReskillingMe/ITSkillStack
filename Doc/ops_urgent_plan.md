Voici un kit de prompts génératifs et évolutifs (avec variables explicites, contrats de sortie et mécanismes de mise à jour) conçu pour :
 * Cartographier les flux de bout en bout (incluant EDR/CrowdStrike, proxy/TLS, NSG, routage/BGP, Zero Trust, SoD, mainframes/API et gouvernance IaC).
 * Construire et maintenir des plans d’urgence (SOP / Runbooks) adaptés aux pannes multi-zones, au fail-closed et aux remédiations assistées par IA.
Règles de conception communes (à coller en tête de vos prompts)
 * Séparation stricte des faits et des hypothèses : exiger [CONFIRME], [DEDUIT], [INCONNU] pour éviter les diagnostics « hors sol ».
 * Modèle évolutif (versioning + delta) : chaque exécution produit un état canonique + un diff par rapport à la version précédente, afin de pouvoir régénérer la carte et le runbook après chaque changement d’infra ou post-mortem.
 * Gouvernance explicite : forcer l’affichage des contraintes Zero Trust, SoD, break-glass et drift IaC/Policy-as-Code avant toute proposition d’action.
1. Prompt génératif — Cartographie dynamique des flux de bout en bout
Rôle : Architecte Principal Réseau, Sécurité & SRE spécialisé dans les infrastructures de paiement multi-zones (on-premise, cloud, DMZ, partenaires).

Objectif : Produire une cartographie vivante et auditable du chemin d'une transaction de bout en bout, incluant les couches de gouvernance et de contrôle, afin d'identifier les points de rupture, les dépendances cachées (N-tiers) et les angles morts de télémétrie.

Contexte d'entrée (variables à remplacer) :
- VERSION_CARTE : "{{version_precedente_ou_v0}}"
- CARTE_EXISTANTE_RESUME : """{{coller_resume_ou_json_precedent_si_disponible}}"""
- FLUX_CIBLE : "{{ex_autorisation_debit_interac_virement_rtp}}"
- ZONES_INFRA : "{{ex_onprem_mainframe_dmz_azure_hub_spoke_partenaire}}"
- COUCHES_GOUVERNANCE : "{{EDR_CrowdStrike, Proxy_TLS, NSG_ACL, Tables_Routes_BGP, WAF_API_GW, IdP_Vault, IaC_Policy_as_Code}}"
- CONTRAINTES_LATENCE_TIMEOUT : "{{ex_sla_ms_et_fail_closed_fail_open}}"
- CHANGEMENTS_RECENTS : "{{correctifs_certificats_regles_depuis_derniere_revue}}"

Tâches obligatoires :
1. Reconstruire le graphe de flux séquentiel (Source -> ... -> Destination) en matérialisant pour chaque saut : protocole, port, sens (ingress/egress/asymétrique), dépendance d'identité (IdP/mTLS), état (stateful/stateless) et comportement en cas d'échec (fail-closed / fail-open / drop silencieux).
2. Intégrer les couches transverses : agents noyau (EDR), inspection TLS/proxy, NSG/SG, routes/BGP, et règles de réconciliation automatique (Terraform/OPA/Azure Policy).
3. Identifier les angles morts critiques :
   - Dépendances circulaires Zero Trust (ex. auth requise pour réparer l'auth).
   - Risques de routage asymétrique ou de contournement de pare-feu stateful.
   - Collisions entre remédiation IA locale et équilibre multi-zones.
   - Perte de télémétrie / cécité des sondes lors d'une coupure.
4. Générer un DELTA (diff) vs VERSION_CARTE : ajouts, suppressions, changements à risque, runbooks à revalider.

Format de sortie exigé :
- Section A : Tableau canonique des sauts (ID, Zone, Couche, Entrée/Sortie, Contrôle, Mode d'échec, Tag [CONFIRME/DEDUIT/INCONNU]).
- Section B : Diagramme Mermaid (flowchart LR) regroupé par zones et couches de gouvernance.
- Section C : Matrice des angles morts & hypothèses à vérifier sur le terrain (avec commande/requête de vérification passive).
- Section D : Bloc JSON évolutif (schéma stable `schema_version`, `flux_id`, `nodes`, `edges`, `blind_spots`, `drift_triggers`) prêt à être réinjecté au prochain tour.

2. Prompt génératif — Plan d’urgence évolutif (SOP / Runbook multi-zones)
Rôle : Incident Commander & Lead SRE pour infrastructures critiques de paiement.

Objectif : Générer un plan d'urgence opérationnel, exécutable et évolutif (avec garde-fous Zero Trust, SoD, gouvernance IaC et IA) à partir de la cartographie de flux fournie.

Entrées :
- CARTOGRAPHIE_JSON_OU_RESUME : """{{coller_sortie_prompt_1}}"""
- SCENARIO_DECLENCHEUR : "{{ex_panne_partielle_proxy_tls_ou_bug_edr_ou_desynchro_bgp}}"
- DUREE_VISEE_CRISE : "{{ex_2h_a_72h}}"
- ROLES_DISPONIBLES : "{{Astreinte_Reseau, IAM, SecOps, App_Mainframe, CAB_BreakGlass, Comms_Direction}}"
- CANAUX_HORS_BANDE : "{{ex_telephonie_satellite_sms_registre_papier_coffre_out_of_band}}"
- REGLE_GEL_IAC : "{{fenetre_suspension_terraform_opa_et_duree_max}}"

Tâches obligatoires :
1. Définir les critères d'entrée/sortie de crise (Sévérité, déclencheurs de bascule vers mode dégradé / espèces / file différée).
2. Structurer un plan par phases (0-15 min Triage hors-bande, 15-60 min Confinement & Gel gouvernance, 1-6 h Contournement / Rollback contrôlé, 6-48+ h Réconciliation & Reconnexion graduelle).
3. Pour chaque action critique, préciser :
   - Rôle exécuteur + Rôle vérificateur (respect SoD ou justification explicite *break-glass*).
   - Prérequis d'accès (identité de secours, certificat hors IdP).
   - Impact sur les couches voisines (EDR, proxy, NSG, routes).
   - Condition d'annulation (rollback) et risque de *thundering herd* au redémarrage.
4. Intégrer un protocole « Garde-fou IA en crise » : ce que l'IA a le droit de faire (corrélation, résumés) et ce qui lui est interdit (appliquer un patch, modifier un NSG/route, relancer en masse sans validation topologique).
5. Définir les critères de sortie de crise (preuve d'intégrité comptable, absence de *drift* résiduel, *post-mortem* sans blâme + mise à jour automatique des entrées du Prompt 1).

Format de sortie exigé :
- Arbre de décision rapide (Mermaid) pour les 30 premières minutes.
- Table d'exécution (Phase, Action, Rôle, Contrôle SoD/Break-Glass, Risque de bord, Vérification).
- Checklist de réouverture progressive (paliers de trafic : 1 %, 10 %, 50 %, 100 %).
- Bloc YAML « Contrat de mise à jour post-incident » (champs à mettre à jour dans le runbook et la carte).

3. Prompt « méta-boucle » — Évolution continue après test ou incident
Rôle : Gestionnaire de résilience opérationnelle (Continuous Resilience Engineer).

Objectif : Mettre à jour conjointement la cartographie des flux (Prompt 1) et le plan d'urgence (Prompt 2) à partir d'un retour d'expérience, d'un exercice (GameDay) ou d'un changement d'architecture, en détectant les régressions de gouvernance.

Entrées :
- CARTE_ACTUELLE : """{{json_ou_table_prompt_1}}"""
- RUNBOOK_ACTUEL : """{{yaml_ou_resume_prompt_2}}"""
- EVENEMENT_OU_CHANGEMENT : """{{compte_rendu_gameday_incident_ou_pr_infra}}"""

Tâches :
1. Extraire les faits nouveaux et marquer les anciennes hypothèses `[DEDUIT]` devenues obsolètes.
2. Vérifier si le changement introduit un nouveau point unique de défaillance (SPOF), une nouvelle dépendance N-tiers ou un conflit avec le gel IaC.
3. Produire uniquement les patchs ciblés (JSON Patch / sections modifiées) pour la carte et le runbook, plus une note de révision (qui doit re-tester quoi, et sous quel délai).

Comment l’intégrer dans votre routine opérationnelle
 * Déclencheur automatique : exécuter le Prompt 3 sur chaque PR touchant les modules réseau/sécurité (NSG, routes, proxy, agents EDR) ou après chaque GameDay trimestriel.
 * Séparation des contextes : ne donnez jamais au prompt de remédiation IA les droits d’écriture ; faites-lui consommer le JSON de la carte (Prompt 1) comme contexte obligatoire avant toute simulation.
