# Gemello digitale di PRIMO

[Read in English](README-EN.md)

Questa cartella contiene il gemello digitale di PRIMO, la riproduzione virtuale del manipolatore utilizzabile con **RoboDK**. Ti permette di provare i movimenti del robot e di studiare il suo comportamento prima di collegarlo a hardware reale.

## Prova Primo-1.2 online

Non serve installare nulla: puoi aprire la simulazione direttamente nel browser con **RoboDK for Web**:

**[Apri la simulazione PRIMO (Pick and Place)](https://web.robodk.com/lnk/3132343231233832)**

La simulazione è un esempio di *pick and place*, in cui il manipolatore prende e sposta un oggetto. Puoi usarla per:

- vedere come si muove PRIMO in un ciclo di lavoro completo;
- capire come lavorano insieme i giunti e il polso sferico;
- sperimentare modifiche ai movimenti prima di applicarle al robot reale.

## Contenuto della cartella

Il gemello digitale è pensato per essere aperto con RoboDK in locale, dove puoi modificare la scena, i percorsi e i parametri del robot. Per le istruzioni di montaggio e di configurazione del robot reale, consulta il [manuale ufficiale di PRIMO](https://crearobotics.github.io/PRIMO-Docs/cos_e_la_robotica/).

## Post processor e connettore per RoboDK (beta)

Per passare dalla simulazione al robot reale stiamo sviluppando due componenti:

- **Post processor**: traduce i programmi creati in RoboDK (percorsi, movimenti, attese) in un programma che il controllore di PRIMO è in grado di eseguire. In questo modo puoi preparare il lavoro in simulazione e caricarlo poi sul robot.
- **Connettore (driver) per il robot**: collega RoboDK direttamente a PRIMO. Ti permette di muovere il robot reale dalla simulazione, eseguire i programmi in tempo reale e tenere allineati il gemello digitale e il robot fisico.

Sono ancora in **fase beta**, quindi per ora non li trovi in questa cartella. Ma se pensi che possano esserti utili, non esitare a contattarci! Scrivici su [Discord](https://discord.com/invite/ezhwUz77eK) o a [info@crearobotics.com](mailto:info@crearobotics.com): ti mandiamo volentieri tutto il materiale e ci farebbe davvero piacere migliorarli insieme a te.

## Serve aiuto?

Se hai domande sulla simulazione o vuoi condividere i tuoi esperimenti, scrivici sul nostro [server Discord](https://discord.com/invite/ezhwUz77eK).

[← Torna alla pagina principale](../README.md)
