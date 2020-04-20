# Programmation multi agent en réseau

Comment implémenter la programmation multi-agent: penser les processus en réseau comme des threads et exploiter un mecanisme de promesse de valeur pour cacher leur existence et les difficultés qu'ils induisent.

---------------------

Exemple:

L'agent A (un client sur un ordinateur distant, connecté au "serveur dabsic") manipule c

L'agent B (un autre client) veut calculer a = b + c

La demande de lecture de 'c' est mise en attente, le temps que l'agent A ai eu le temps de finir ses calculs.
Néanmoins, l'opération n'est pas bloquée! Le champ a va valoir "b + c" (ceci n'est pas une string! c'est un arbre de calcul, évidemment) et indiquera être en attente.

Si un autre calcul exploite "a", par exemple, d = a + 2, alors il sera regardé si a est maintenant calculable.
Si c'est le cas, a sera calculé, sinon d vaudra "a + 2".

Si une lecture nécessitant le résultat est fait, par exemple si l'opération e[d] = f est réalisée, alors, a ce moment
la seulement, l'opération sera bloquante en attente que l'opération d soit calculable.

Une fois qu'une opération en attente est calculé, son résultat est stocké et l'opération en mémoire est jetée.
Si on veut "garder en mémoire" une suite d'opération, il faut faire une fonction: ceci n'est pas un mécanisme de fonction mais un mécanisme permettant de simplifier la programmation multithreadé/réseau de Dabsic en la masquant complètement ! (en étant optimiste, il y a certainement plein de problèmes qui se pointeront à l'implémentation)

---------------

Il est peut etre possible a l'aide de ce mecanisme de faire de la programmation réseau sans avoir a prendre en considération le moindre aspect réseau, voir sans avoir a prendre en considération la programmation concurrente du tout... enfin, je suis peut etre trop optimiste <3

Mais si c'était possible, cela serait un nouveau niveau de "hauteur" pour un langage de programmation, à ma connaissance réduite, évidemment... le premier langage réseau?

# Surcharge d'opérateur

Il en faut. Pour faire des opérations entre vecteur, par exemple... Quitte a ce que cela soit très codifié.
Il serait interessant de permettre de créer des nouveaux opérateurs.

# Pack/Unpack

Peut remplacer le polymorphisme paramétrique ou le completer.

X=5
Y=7
Position = [X=X, Y=Y] ' On créer un packet => Cela revient a faire de Position un noeud Dabsic. Ca coule de source
Pixel(X, Y) 'On appelle la fonction pixel avec ses deux paramètres
Pixel(Position) 'On l'appelle avec un type a priori invalide, mais dont le contenu matche les paramètres
