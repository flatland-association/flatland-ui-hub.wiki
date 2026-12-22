# 2026-22-12 Railway Gang
## Ziele
* Beyond Plan B, was müssen wir für die Januar Events vorbereiten (Webinar & Abschluss). Beyond January besprechen wir im 2027.
* Ready for implementation durchgehen und Vorgehen klären, insbesondere Contribute und Merge Process

## Traktanden / Protokoll
* Merge Explore_DB zu MAIN - Wie vorgehen?
  * Manuel M mergt. Siehe Ticket: https://github.com/flatland-association/flatland-ui-hub/issues/258
  * D3.3 können wir den aktuellen Stand übermitteln. Daniel würde informieren, wenn gewisse Sachen rausgenommen werden könnten. https://github.com/flatland-association/flatland-ui-hub/issues/256
* Contribute Prozess - Wie machen wir das in Zukunft? (Siehe u.a. Vorschlag vor Plan B von Christian und Manuel mit Feedback von Daniel)
  * Machen wir, wenn alle wieder da sind
* Statusupdate Webinar
  * Nicht behandelt
* Statusupdate Demo am Abschlussevent
  * Kurze Besprechung Ticket
* Kanban Board - Start mit Ready to implement und dann Backlog
  * nicht behandelt
* AMLD
  * Siehe Ticket: https://github.com/flatland-association/flatland-ui-hub/issues/154 - Christian macht sich Gedanken zur Online-Version.
* Diskussion über Workshop am 27.1 und Teilnahme. U.a. im Kontext der noch verbleibenden Stunden und Beitrag. Klärung im Januar


# 2026-11-10 Railway Gang
## Ziele
* Gemeinsames Verständnis und Übersicht für die verbleibenden Arbeiten Plan B
  * Wichtigster fehlender Puzzle-Stein: Agent/Policy -> Manuel kontaktiert Roman und weist ihm ein [Ticket](https://github.com/orgs/flatland-association/projects/3/views/1?pane=issue&itemId=299990410&issue=flatland-association%7Cflatland-ui-hub%7C186) zu. 

## Traktanden
* Walk-Through aktueller Stand Experiment-Setup, insbes. welche Policy (MM, ChE)
  * Frage Gereon zu Fragebogen: Weshalb 5/7 Optionen und nicht überll 5? -> Frage an Samira
* Plan Anwesenheiten zwischen den Experimenten
  
  Ablauf:
  * 23.11. User Studies
  * 24.11. Auswertung FHNW
  * 25.11. Feedbach FHNW an Flatland
* Unterstützung UX vor und während der Experimente beim UI
  * DB würde Lorena (UX-leri) einspannen, falls gewollt/nötig


# 2026-11-03 Railway Gang Vertiefungssession

## Mögliche Themen
* Walk-Through aktueller Stand Experiment-Setup (MM, ChE)
* Aktueller Stand (jede:r)
* ~~Zeitplan und Verantwortlichkeiten (ev. von Samira und wir ergänzen)~~
* Nächste Tätigkeiten schärfen bis zum nächsten Meeting (MM)
* Input: Kanban und Zusammenarbeit - (MM, ChE) --> mangels Zeit nicht bearbeitet
* Outlook, ~~Vision~~ und Ideen (db?)

# 2026-10-27 Railway Gang

## Ziele
* Gemeinsames Verständnis und Übersicht für die anstehenden Arbeiten Plan B

## Traktanden
* (MM) Blick aufs [Board](https://github.com/orgs/flatland-association/projects/3): alles drauf, woran wir arbeiten? Ziel Plan B, Rest zurückstellen.
  * Frage: Welche Policy/Agent verwenden wir in den Experimenten? -> _Diskussion/Entscheid_: Brauchen wir wirklich RL-Agent für Plan B? Nicht zwingend, aber nice to have. Roman versucht zeitnah etwas mit PPO
  * Frage: Reflexion unmittelbar nach Entscheid oder nach Szenario (mit potentiell mehreren Entscheiden)? Wurde das schonmal besprochen? -> _Diskussion/Entscheid_: db hat Konzept Samira so verstanden, mal fahren mit unmittelbar nach Entscheid und in Evaluation Umgang damit verfeinern. 
  * Frage: Wie soll ein Tutorial aussehen? Ein "Probeszenario"? Video? ...? -> _Diskussion/Entscheid_: ein paar Screens zeigen (links Ereignis, Mitte Fahrplan, rechts Steuerungselement), eher High-Level mit verbalen Erklärungen von Samira. (Im: in Hinterhand behalten 10-Sekunden-Video).
  * Frage: Welche Grössen / KPI / Impact analysis / ... soll den Dispatchern angezeigt werden (was interessiert sie und hilft ihnen überhaupt)? -> _Diskussion/Entscheid_: MM energieeffizenz-reward in flatland-rl nur sinnvoll mit acceleration-delta. Wir nehmen Verspätung (ist gefaket oder nicht umsetzbar).
* (ChE) Auf wen darf ich bei folgenden Aufgaben für Plan B zugehen, um kurz Design-Entscheide zu besprechen (Pull-Prinzip) und Review?  -> _Diskussion/Entscheid_: 1 Stunde ChE mit Adrian Freitag.
  * [pr #146](https://github.com/flatland-association/flatland-ui-hub/pull/146) gewisse UI-Elemente anpassen/ausblenden für die Experimente
  * [pr #148](https://github.com/flatland-association/flatland-ui-hub/pull/156) Experiment-Workflow implementieren: "geführtes Experiment starten", 4 Szenarien durch und dann Questionnaire.
  * [pr #157](https://github.com/flatland-association/flatland-ui-hub/pull/157) Logging für Plan B, erweiterter Session-Export mit Clicks etc.
* (DB) Frage: Paris: Workshop mit anderen. Mo oder Mi. Di ist ja Abschluss.
  * Präferenz MM: grundsätzlich MO
* Varia:
  * _Diskussion/Entscheid_: MMgeht nochmals auf Samira nach Iteration mit den aktuellen Findings.
  * _Diskussion/Entscheid_: Questionnaire allenfalls mit iPad daneben lösen? Habe nicht Erwartung, dass schon integrieren für Plan B.
  * _Diskussion/Entscheid_: Suggestions / Co-Learning? Bei zweiter Runde Dezember ev. Experiment mit Kontrollgruppe. Entscheid liegt hier bei Samira. Ansicht sonst ist die aus co-learning mit Eingabemöglichkeit für eigene Action.


### Weitere Traktandnen -> eher für Vertiefungssession?

* (ChE) Frage: wieviel Rücksicht nehmen auf explore_db bis Plan B (auf main) durch sind? Soll explore_db später 1:1 auf main oder was ist die Absicht?

Vorschlag zur Diskussion zu Traktandum "Wieviel Rücksicht"
MAIN ist die stabile, testbare und verständliche Version für Samira, Disponenten sowie Demonstrationen. Für Qualität, Stabilität und Nachvollziehbarkeit liegt die Verantwortung bei Flatland.
 
explore_db dient als Raum für Experimente, neue Konzepte, Co-Learning der KI, Director Mode sowie die Bewertung und Erklärung von Entscheidungen. Der Branch ist bewusst als Innovationsraum gedacht. Dabei kann explore_db nur ein Beispiel sein; künftig können weitere explorative Branches oder Umgebungen entstehen, um neue Ideen auszuprobieren, ohne die Stabilität von MAIN zu gefährden. Die Verantwortung liegt primär bei den jeweiligen Contributoren.
 
Aktuell läuft einiges noch parallel und das ist auch gut so, denn wir brauchen noch recht viel exploration um das Theme verstehen zu können und wissen aufbauen zu können.Deshalb sollte aus unserer/meiner Sicht weiterhin explorative(r) Branch (s) bestehen bleiben, um neue Konzepte, Experimente und Lernansätze unabhängig von den Stabilitätsanforderungen von MAIN vorantreiben zu können.
 
Der Wissenstransfer von Experimenten nach Flatland beziehungsweise MAIN ist grundsätzlich gewünscht, sollte aber aktuell noch nicht zu stark formalisiert 
werden. Hier benötigen wir vermutlich zusätzliches Flatland-Wissen, um einen geeigneten Prozess zu definieren.
(TBD = To be discussed/decided)

* CHE & MM : Stabilität halten für Experimente. Wichtige Changes doch schon integrieren.
* TBD [fix: Terminology glossary and inventory by aiAdrian · Pull Request #113 · flatland-association/flatl…](https://github.com/flatland- association/flatland-ui-hub/pull/113) - Terminology würde ich gerne jetzt schon drin haben in beiden.
* TBD: Tasks aus Evaluation von Samira. Wer macht sie und die würden dann in MAIN gehen und von dort zurück nach explored_db
* TBD: Co-Learning des Menschen. Verbessertes Simulationsmodul un Input für KI zum lernen könnte schon genutzt werden.
* AE, RL, GV: Experimente rund um Co-Learning der KI (nicht des Menschen) und Direktor Mode in Explore_DB
* TBD: e2e testsuite, resp. Playwright integration GV vs aktueller Stand MAIN
* TBD: Begrifflichkeit Automatisierung und Interaction Mode. Aktuell verweisen wir auf die Unterteilung im Vorhaben und brauchen das u.a. auch um Widgets zu beschreiben. Ich will das geradeziehen und ein besseres Human Factors Konzept einbinden. Vorschlag wäre das in Explore_DB zu bauen


# 2026-10-13 Railway Gang

## Ziele
* Start der gemeinsamen Zusammenarbeit an Flatland UI Hub - Schritt für Schritt
* Besonderer Fokus: Umsetzung Plan B AI4REALNET User Study 
  * Klären, was es noch alles braucht
  * Festhalten, wer dafür verantwortlich ist
* Klären des Prozesses und Erwartungen für PR und mergen in Main
* Grobplanung Verprobung BZ Ende Nov/Dez

## Traktanden
* Plan B für User Study als (neues) Ziel/Meilenstein für Flatland UI
  * Was müssen wir machen in Flatland UI und wer für was erreicht werden.
  * Fokus der Arbeiten bis im Dezember ist Bereitschaft für die Evaluation

* Stand Feedback WoZ - FHNW Tec und Interactive AI 5' (Frage: ist damit allgemein Plan B gemeint? Weil InteractiveAI ist hier irrelevant)
  * Wir arbeiten an einem

* Stand Snoopy 5' -> obsolet, Meeting wurde verschoben
  * Unabhängig von den User Studies

* Grobplanung Verprobung BZ Ende Nov/Dez
  * Idee alles in einem Sprint
  * Kernteam definieren das Plan macht

Später
* Blick auf das Kanban Board - 15'
  * laufende Aktivitäten
  * Aktivitäten die bereit sind 3) Klären welche gezogen werden
* Vorgehen Mergen hin zu Main - 10'
  * [prs why](https://ecosystem4engineering.substack.com/i/110226259/why-use-pull-requests) -> Reihenfolge und Abhängigkeiten
  * [prs how](https://ecosystem4engineering.substack.com/i/110226259/how-to-use-pull-requests-effectively) -> kurze Lebenszeit, Review-Erwartung kommunizieren

# 2026‐08‐20 Vorbereitung MeetUp AI4REALNET RAILWAY (flatland_ui)

## Ziele
* Develop an MVP for Flatland_UI to conduct an experiment with dispatchers in the field of co-learning
* Gain familiarity with the basic functionalities of the Flatland_UI platform
* Create an initial version of the product vision
<img width="403" height="302" alt="IMG_1141" src="https://github.com/user-attachments/assets/da7d0258-a9fd-4b8d-a2ed-17349d54e85a" />


## Subgoal

Translated with DeepL.com (free version)

In German (first draft):
* MVP von Flatland_UI um damit ein Experiment mit Dispatchern machen zu können im Bereich Co-Learning
* Basisfunktionalitäten kennen der Plattform Flatland_UI
* Produktvision in einer ersten Version

## Subziel
* Collaborate on the topic and bring others, such as Flatland or FHNW or RTE, on board
* Publish findings for AI4REALNET—Close the Human-AI Gap with real-world experiments

In German (first draft)
* Gemeinsam am Thema arbeiten und andere, wie Flatland oder FHNW or RTE ins Boot bringen
* Veröffentlichungen für AI4REALNET - Close the Human-AI Gap mit echten Experimenten
 
 
## Agenda
 Di - Ins Thema kommen - Motivation - Produktvision - Einstieg in Flatland_UI 

| Zeit | Beschreibung | 
| --- |  --- | 
| Mi - Statusabgleich |  | 
| 8:00 - 9:00 |  Demos | 
| 9:00 - 9:45 |  Architektur der Plattform - Kernelemente | 
| 9:45 - 12:00 | WorldCafé - Tische mit Themen. Die einer Runde schärfen | 
| 13:00 - 16:00 | WorkingSession | 
| 16:00 - 17:00 | Demo / Feedback | 
 
| Zeit | Beschreibung | 
| --- |  --- | 
| DoMo |  |
| 8:00 - 12:00 | Workingsession |
| 12:00 | Wrap UP |


Availabilities
* Tuesday evening: Roman, Gereon, Antoine, Daniel
* Wednesday during the day: Roman, Adrian, Gereon, Samira, Antoine, Daniel
* Wednesday 16:00 - 17:00 Demo session: Alain (Daniel will ask some more on Monday)
* Thursday morning: Roman, Adrian, Gereon, Antoine, Daniel, Manuel S. 
* Thursday afternoon: Manuel S., Daniel, ??


Topics collection (brainstorm, will be prioritized during the workshop, please add your topics)
* combining branches / consolidation of work - we all worked in separate branches. 
* product vision https://github.com/aiAdrian/flatland_ui/wiki/Product-Vision
* updating flatland to 4.3
* collaboration - how do we work together on the solution after the meeting
* multi language
* hosting, naming etc of the solution


Current relevant branches
* Main https://github.com/aiAdrian/flatland_ui/wiki/Product-Vision
* Roman and Gereon with new director mode and goal oriented agents https://github.com/aiAdrian/flatland_ui/tree/roman/director-strategies-shift-review
* Gereon Branch https://github.com/aiAdrian/flatland_ui/tree/gereon/goal_oriented_agents
* Daniel Basis for solution on render, Integrated and changed (widgets/UI) also Roman and Gereons Solution:

Additional infos:
* [Video](https://inesctecpt.sharepoint.com/:v:/r/sites/AI4REALNET/Shared%20Documents/Team_Rail/SBB%20Demo%20MVP/Bildschirmaufnahme%202026-08-21%20um%2009.42.14.mov) from Roman on co-learning 
* Slow Solution from Daniel on render https://flatland-ui.onrender.com

## Results 

### Goals and Idea Collection start

<img width="428" height="571" alt="IMG_1149" src="https://github.com/user-attachments/assets/75d971e6-74ca-44c6-9b70-3ba25d8a0dfd" />

<img width="571" height="428" alt="IMG_1150" src="https://github.com/user-attachments/assets/9d3e069e-8fd1-46f9-a997-134f862f8c80" />

### Discussion and decision on pilot

<img width="571" height="428" alt="IMG_1151" src="https://github.com/user-attachments/assets/ceff4a06-6229-48dd-8826-b0bd3b85e6d6" />


### Co-Learning Process
<img width="428" height="571" alt="IMG_1153" src="https://github.com/user-attachments/assets/9d998026-8a03-4568-bda3-3f51719f734f" />

### Workshop Feedback

<img width="428" height="571" alt="IMG_1165" src="https://github.com/user-attachments/assets/829f9517-8c22-4af4-8ba8-675be522ad01" />

###  Next Steps/Workshop Idea
<img width="571" height="428" alt="IMG_1154" src="https://github.com/user-attachments/assets/891e2691-613a-41a0-85cf-fe0871eda508" />
