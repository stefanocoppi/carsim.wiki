**15-18 Luglio 2024: Inizio con rigidbody che cade su un piano, soggetto alla gravità.**

Inizio del primo prototipo in Godot 4.2. Ho creato un piano, con la sua mesh di collisione. Ho creato un body, che per ora è un box con un rigidbody e l'ho posizionato ad una certa altezza. Il Body cade per effetto della forza di gravità e si ferma sul piano.
Ho aggiunto un RayCast3d per verificare la collisione tra Body e piano.

**19 Luglio 2024: Auto che cade su un piano, con le ruote che si riposizionano al contatto**

Ho importato un modello 3D di auto provvisorio, dotato di ruote. Ho usato il RayCast3D per calcolare la corsa della sospensione e posizionare la ruota al contatto con il piano. Ho impostato il motore fisico a 240Hz.

**21 Luglio 2024: calcolo forze molla ed ammortizzatore.**

Ho calcolato le forze verticali generate dalla molla (Legge di Hooke) e dall'ammortizzatore (con costanti di smorzamento differenziate per bump e rebound).
La forza viene applicata a ciascun angolo dello chassis.