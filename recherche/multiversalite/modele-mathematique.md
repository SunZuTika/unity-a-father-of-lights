# Première formalisation mathématique

## 1. Histoires et branches

Soit (T) un ensemble de temps ordonné et (X) un espace d'états. Une histoire est une application :

[
h:T\rightarrow X.
]

Un arbre d'histoires est un ensemble (\mathcal H) muni d'une relation de préfixe. Deux histoires (h_1,h_2\in\mathcal H) partagent leur passé jusqu'à (t_0) si :

[
\forall t\leq t_0,\quad h_1(t)=h_2(t).
]

Elles divergent après (t_0) s'il existe (t>t_0) tel que (h_1(t)\ne h_2(t)).

Cette construction formalise un arbre de possibilités. Elle ne prouve pas que toutes les histoires sont physiquement réalisées.

## 2. Agents et décisions

On peut enrichir l'état par un ensemble d'agents (A), un ensemble de choix admissibles (C(a,x,t)), et une règle de transition :

[
x_{t+1}=F(x_t,a_t,c_t).
]

Pour un état donné, plusieurs choix peuvent produire plusieurs états successeurs :

[
\operatorname{Succ}(x_t,a_t)
=
\{F(x_t,a_t,c):c\in C(a_t,x_t)\}.
]

Le modèle ramifie si cet ensemble contient plusieurs successeurs distincts.

**Limite :** plusieurs successeurs dans un modèle de décision représentent d'abord des possibilités. Leur interprétation comme univers simultanément réels est une hypothèse physique supplémentaire.

## 3. Histoires subjectives

Pour un agent (a) dans une branche (h), définissons une histoire accessible :

[
\mathcal E_a(h,t)
=
(\mathcal M_a(h,t),\mathcal O_a(h,t)),
]

où (\mathcal M_a) désigne sa mémoire accessible et (\mathcal O_a) les observations accessibles dans cette branche.

La continuité vécue peut être étudiée à partir de la succession de ces états accessibles. Cette définition est un outil de modélisation, pas une théorie achevée de la conscience.

## 4. Proposition élémentaire

**Proposition (préfixe commun).** Si deux histoires d'un arbre partagent le même préfixe jusqu'à (t_0), alors toute propriété définie uniquement à partir de ce préfixe a la même valeur pour les deux histoires.

**Preuve.** Les restrictions des deux histoires à l'intervalle antérieur ou égal à (t_0) sont égales. Toute fonction de ce préfixe reçoit donc le même argument et produit la même valeur. (square)

Cette proposition est mathématiquement élémentaire. Elle ne démontre ni la conservation physique de l'information ni la duplication d'une conscience.

## 5. Croissance combinatoire

Si chaque nœud possède exactement (b) successeurs et si l'arbre a une profondeur (n), le nombre de feuilles est :

[
N_n=b^n.
]

Pour des bifurcations binaires idéales, (N_n=2^n). Ce résultat est combinatoire et ne doit pas être interprété comme un dénombrement d'univers physiques sans hypothèses supplémentaires.

## 6. Prochaines exigences mathématiques

- Définir la relation d'identité entre agents situés sur des branches différentes.
- Définir une mesure sur les branches, si une telle mesure est pertinente.
- Définir une notion rigoureuse d'information globale et locale.
- Étudier les arbres continus ou non dénombrables de possibilités.
- Spécifier les conditions sous lesquelles une dynamique physique induit la structure de branches.
