# Activity Log

*Version 1.2 — 2026-07-23*

Auto-generated, append-only record of every file added, removed, or changed under `user/pages/` and `user/themes/mod-quark/` on the live server, one section per night — **newest entry at the top**. Written by a dedicated `activity-log.sh` cron — no human edits this file, and nothing in it is curated.

**This repo stays documentation-only.** This file does not re-introduce git-tracking of live site content (that model was retired with the Grav 1.7 → 2.0 migration — see `archive/` for the frozen pre-migration snapshot, and RUNBOOK.md for why). Full-file recovery is Grav's own nightly full-site backup, not this file. What lands here is only the *text of the diff itself* — the same way a changelog entry is text about a change, not the change. The mechanism: a local, unpushed shadow copy of `user/pages/` and `user/themes/mod-quark/` is diffed against the live directories each night, the diff text is inserted at the top of this file, and the shadow is refreshed to match live for tomorrow's comparison. Nothing about the shadow copy or the comparison touches GitHub — only this file's text does.

This is **not** a replacement for `CHANGES.md` or `RUNBOOK.md`. Those stay for deliberate, human-written decisions (structural changes, migrations, fixes worth explaining). This file exists so that a change made by anyone — including a student SSHed in editing a `.twig` file directly, with no admin panel and no expectation they'll describe anything — still shows up somewhere with a real diff behind it. If a night's entry turns out to matter, it's worth writing a proper line in `CHANGES.md` and pointing back here.

Format:

```
### YYYY-MM-DD

<unified diff text, or "added"/"removed" for new or deleted files>
```

Nights with no changes get no entry — this file only grows when something actually changed. New entries are inserted directly below this line, so the top of the file is always the most recent change.

<!-- ACTIVITY-LOG:NEW-ENTRIES-BELOW -->

### 2026-12-26

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/01.robots/02._robots/feature-images.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/01.robots/02._robots/feature-images.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/01.robots/02._robots/feature-images.md	2026-07-14 12:15:17.386858179 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/01.robots/02._robots/feature-images.md	2026-12-25 20:49:42.002827713 +0000
@@ -6,6 +6,14 @@
 class: small
 features:
     -
+        image: xylem.jpg
+        header: 'Xylem (Vet Bot)'
+        text: 'Blair Bunnybots 2026'
+    -
+        image: phloem.jpg
+        header: 'Phloem (Rookie Bot)'
+        text: 'Blair Bunnybots 2026'
+    -
         image: tumbleweed.jpeg
         header: Tumbleweed
         text: 'FRC 2026'
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/01.robots/02._robots: phloem.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/01.robots/02._robots: xylem.jpg
diff -ru /srv/.activity-shadow/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md /srv/robot-grav-site/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md
--- /srv/.activity-shadow/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md	2026-11-12 03:07:00.446792414 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md	2026-12-25 20:25:40.716546074 +0000
@@ -18,11 +18,11 @@
     -
         icon: 'fa fa-microchip'
         header: Electronics
-        text: 'Coming soon!'
+        url: /about-us/subteams/electronics
     -
         icon: 'fa fa-briefcase'
         header: Business
-        text: 'Coming soon!'
+        url: /about-us/subteams/business
 image_align: center
 text_align: center
 published: true
Only in /srv/.activity-shadow/user/pages/02.about-us/subteams/23.mechanics: 01._data-science
Only in /srv/.activity-shadow/user/pages/02.about-us/subteams/23.mechanics: 01._data-science-hero
Only in /srv/robot-grav-site/user/pages/02.about-us/subteams/23.mechanics: 01._mechanics-gallery
Only in /srv/robot-grav-site/user/pages/02.about-us/subteams/23.mechanics: 01._mechanics-hero
Only in /srv/.activity-shadow/user/pages/02.about-us/subteams/23.mechanics: 02.historical-scouting
Only in /srv/.activity-shadow/user/pages/02.about-us/subteams/23.mechanics: 03.current-scouting
Only in /srv/robot-grav-site/user/pages/02.about-us/subteams: 24.electronics
Only in /srv/robot-grav-site/user/pages/02.about-us/subteams: 25.business
```


### 2026-12-20

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/modular.md /srv/robot-grav-site/user/pages/04.bunnybots/modular.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/modular.md	2026-12-16 04:35:43.974223698 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/modular.md	2026-12-19 04:06:37.229921913 +0000
@@ -1,5 +1,5 @@
 ---
-title: Bunnybots
+title: 'Blair Bunnybots'
 content:
     items: '@self.modular'
 body_classes: 'modular title-h1h2 header-dark header-transparent'
```


### 2026-12-19

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/01._top/hero.md /srv/robot-grav-site/user/pages/04.bunnybots/01._top/hero.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/01._top/hero.md	2026-08-11 20:12:00.143394590 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/01._top/hero.md	2026-12-18 04:53:12.575377290 +0000
@@ -7,7 +7,4 @@
 media_order: '_MG_5395.jpg, mg_5391.jpg, _MG_7505.jpg, image_2026-07-22_221759859.png, image_2026-07-22_222439532.png'
 ---
 
-# **Blair Bunnybots**
-
-
-### Save the date! Bunnybots is on Saturday, December 12, 2026
\ No newline at end of file
+# **Blair Bunnybots**
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-12-16 04:40:29.780745709 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-12-18 19:53:02.495297018 +0000
@@ -5,10 +5,14 @@
 menu: 'Text: top'
 ---
 
-**Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2025-26 event — our seventh — drew 18 teams from across the Chesapeake region. 
+**Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2026 event — our eighth — drew 24 teams from the Chesapeake region and beyond. 
 
-With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning. For convenience, we've also linked the Bunnybots 2026 Field CAD [here](https://cad.onshape.com/documents/64e1f8ff99a95de30b13de3e/w/7a690c89b0554ebadbc22750/e/97f11d9359e5b923c6e6faf5?configuration=default&renderMode=0&uiState=6afcbb9e51bc5500a84df590).
+Inspired by [Team 1540](https://www.team1540.org/bunnybots) in Portland, Oregon, we developed our own Bunnybots to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning. 
 
-**During lunch at 2026 Bunnybots, FIRST Ladies and Team 449 will be hosting a Women in STEM Luncheon, and we'd love for you and your team to join us! Anyone interested in gender inclusion in FIRST is welcome, and we especially encourage girls who are new to FIRST to come.**
+Find the Bunnybots 2026 Field CAD [here](https://cad.onshape.com/documents/64e1f8ff99a95de30b13de3e/w/7a690c89b0554ebadbc22750/e/97f11d9359e5b923c6e6faf5?configuration=default&renderMode=0&uiState=6afcbb9e51bc5500a84df590).
 
-See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
+**UPDATE: Blair Bunnybots 2026 is in the books! Thank you to all the teams that participated and to all the volunteers who made it work! Congratulations to the winning alliance of Saxon Robotics, Saxon Sparks, and CyberUS!**
+
+And thank you to FIRST Ladies, who helped Team 449 host a [Women in STEM Luncheon](https://www.instagram.com/p/Dg3K_s-j4lG/?img_index=1) at the event.
+
+• See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
```


### 2026-12-18

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/12.GBT/modular.md /srv/robot-grav-site/user/pages/03.community/12.GBT/modular.md
--- /srv/.activity-shadow/user/pages/03.community/12.GBT/modular.md	2026-06-26 17:56:49.824197372 +0000
+++ /srv/robot-grav-site/user/pages/03.community/12.GBT/modular.md	2026-12-17 20:44:58.097301859 +0000
@@ -8,7 +8,7 @@
 onpage_menu: false
 visible: false
 metadata:
-  description: 'Java programming for robotics with FRC Team 449, the Blair Robot Project — learning to code competition robots through our community classes.'
-
+    description: 'Java programming for robotics with FRC Team 449, the Blair Robot Project — learning to code competition robots through our community classes.'
+published: false
 ---
 
```


### 2026-12-17

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-12-10 23:30:23.129496335 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-12-16 04:40:29.780745709 +0000
@@ -9,6 +9,6 @@
 
 With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning. For convenience, we've also linked the Bunnybots 2026 Field CAD [here](https://cad.onshape.com/documents/64e1f8ff99a95de30b13de3e/w/7a690c89b0554ebadbc22750/e/97f11d9359e5b923c6e6faf5?configuration=default&renderMode=0&uiState=6afcbb9e51bc5500a84df590).
 
-**During lunch at Bunnybots, FIRST Ladies and Team 449 will be hosting a Women in STEM Luncheon, and we'd love for you and your team to join us! Anyone interested in gender inclusion in FIRST is welcome, and we especially encourage girls who are new to FIRST to come.**
+**During lunch at 2026 Bunnybots, FIRST Ladies and Team 449 will be hosting a Women in STEM Luncheon, and we'd love for you and your team to join us! Anyone interested in gender inclusion in FIRST is welcome, and we especially encourage girls who are new to FIRST to come.**
 
 See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 03._bunnybots-videos
Only in /srv/.activity-shadow/user/pages/04.bunnybots: 03._bunnybots_gallery
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 04._bunnybots_gallery
Only in /srv/.activity-shadow/user/pages/04.bunnybots: 04._register
Only in /srv/.activity-shadow/user/pages/04.bunnybots: 05._about-bunnybots
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 05._register
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 06._about-bunnybots
Only in /srv/.activity-shadow/user/pages/04.bunnybots: 06.bunnybots-2025
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 07.bunnybots-2025
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/modular.md /srv/robot-grav-site/user/pages/04.bunnybots/modular.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/modular.md	2026-06-26 17:56:49.432182002 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/modular.md	2026-12-16 04:35:43.974223698 +0000
@@ -3,13 +3,12 @@
 content:
     items: '@self.modular'
 body_classes: 'modular title-h1h2 header-dark header-transparent'
-menu: Bunnybots
+menu: 'Blair Bunnybots'
 onpage_menu: '0'
 underconstruction: false
 published: true
 metadata:
-  description: 'Bunnybots, the off-season FIRST robotics tournament hosted by FRC Team 449, the Blair Robot Project, at Montgomery Blair High School.'
-
+    description: 'Blair Bunnybots, the off-season FIRST robotics tournament hosted by FRC Team 449, the Blair Robot Project, at Montgomery Blair High School.'
 ---
 
 [//]: # (This page is just a container for the modules that make up the Bunnybot page)
```


### 2026-12-16

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-12-01 06:03:47.652239573 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-12-16 00:31:53.801245169 +0000
@@ -9,9 +9,7 @@
 
 *Visit our [News page](/about-us/history/news) to view all news.*
 
-**October 11:** [Blair Bunnybots](/bunnybots) 2026 team registration closed with a record high number of signups. 
-
-**September 1:** [Blair Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
+**December 12:** [Blair Bunnybots 2026](/bunnybots) was held at Montgomery Blair High School, [reaching a record-high 24 teams and over 500 participants](https://www.sourceofthespring.com/silver-spring-news/2923719/student-run-bunnybots-tournament-packs-blair-high-school-gym/)!
 
 **August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show)
 
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/02._news/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/02._news/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/02._news/text.md	2026-12-09 23:03:16.625564754 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/02._news/text.md	2026-12-16 00:32:32.848891656 +0000
@@ -6,6 +6,8 @@
 This page stores news about our team—events we participate in, articles published about us, and more.
 
 ## 2026
+
+- **December 12:** [Blair Bunnybots 2026](/bunnybots) was held at Montgomery Blair High School, [reaching a record-high 24 teams and over 500 participants](https://www.sourceofthespring.com/silver-spring-news/2923719/student-run-bunnybots-tournament-packs-blair-high-school-gym/)!
 - **October 11:** [Blair Bunnybots](/bunnybots) 2026 team registration closed with a record high number of signups.
 - **September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
 - **August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show) 
```


### 2026-12-11

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-11-17 20:40:13.800249726 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-12-10 23:30:23.129496335 +0000
@@ -9,4 +9,6 @@
 
 With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning. For convenience, we've also linked the Bunnybots 2026 Field CAD [here](https://cad.onshape.com/documents/64e1f8ff99a95de30b13de3e/w/7a690c89b0554ebadbc22750/e/97f11d9359e5b923c6e6faf5?configuration=default&renderMode=0&uiState=6afcbb9e51bc5500a84df590).
 
+**During lunch at Bunnybots, FIRST Ladies and Team 449 will be hosting a Women in STEM Luncheon, and we'd love for you and your team to join us! Anyone interested in gender inclusion in FIRST is welcome, and we especially encourage girls who are new to FIRST to come.**
+
 See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-24 13:15:17.920103582 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-12-10 17:33:34.714387258 +0000
@@ -10,14 +10,12 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.6](https://drive.google.com/file/d/18vs25FAnQrmLdQZEu21GJo7hQNtLvrer/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.7](https://drive.google.com/file/d/1r_HY9eLEUrIDSGLgYQD7owvX8_Ee7C6g/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 06](https://drive.google.com/file/d/1wVZ13opNwhvPpbEErcMymD2xEkXvDczO/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 07](https://drive.google.com/file/d/1FFxQX1_VRZ9cD33rvxU9r0wZHzUO1TdQ/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [2026 Bunnybots Schedule](https://docs.google.com/document/d/1qHn4qSf-Ik0uNlEhJ2bSmxH2MPDTrJ7R2vjY6pwJIGk/edit?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
-<br>
 [The Bunnybots Alliance (TBA)](https://blair-robot-449.shinyapps.io/the_bunnybots_alliance/?classes=nounderline,button,btn-block&target=_blank)
 <br>
 
```


### 2026-12-10

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/02._news/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/02._news/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/02._news/text.md	2026-09-08 00:44:26.427407195 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/02._news/text.md	2026-12-09 23:03:16.625564754 +0000
@@ -6,6 +6,7 @@
 This page stores news about our team—events we participate in, articles published about us, and more.
 
 ## 2026
+- **October 11:** [Blair Bunnybots](/bunnybots) 2026 team registration closed with a record high number of signups.
 - **September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
 - **August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show) 
 - **August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
```


### 2026-12-02

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-10-12 15:44:52.285429637 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-12-01 06:03:47.652239573 +0000
@@ -22,3 +22,4 @@
 **May 25:** "[Blair Robotics Team Delivers Best-Ever Finish at World Championship](https://mocoshow.com/2026/05/25/blair-robotics-team-delivers-best-ever-finish-at-world-championship/)" (The MoCo Show)
 
 **April 28:** "[The Blair Robot Project Heads to FIRST Championship Again After DMV Win](https://www.sourceofthespring.com/silver-spring-news/2912014/the-blair-robot-project-heads-to-first-championship-again-after-dmv-win/)" (Source of the Spring)
+ <a  id="videos" />
\ No newline at end of file
```


### 2026-11-25

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-23 03:03:37.279364609 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-24 13:15:17.920103582 +0000
@@ -18,6 +18,8 @@
 <br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 <br>
+[The Bunnybots Alliance (TBA)](https://blair-robot-449.shinyapps.io/the_bunnybots_alliance/?classes=nounderline,button,btn-block&target=_blank)
+<br>
 
 ---
 
```


### 2026-11-23

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-22 00:40:47.506252833 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-23 03:03:37.279364609 +0000
@@ -10,9 +10,9 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.5](https://drive.google.com/file/d/11DDjsa4vKwdf1FXBgLvVVwAEip04y7V3/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.6](https://drive.google.com/file/d/18vs25FAnQrmLdQZEu21GJo7hQNtLvrer/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 05](https://drive.google.com/file/d/1NfKsqjZuREXQNA_bFQ950_JJdvB1-_IX/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 06](https://drive.google.com/file/d/1wVZ13opNwhvPpbEErcMymD2xEkXvDczO/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [2026 Bunnybots Schedule](https://docs.google.com/document/d/1qHn4qSf-Ik0uNlEhJ2bSmxH2MPDTrJ7R2vjY6pwJIGk/edit?classes=nounderline,button,btn-block&target=_blank)
 <br>
```


### 2026-11-19

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-15 23:36:05.781537548 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-18 23:57:42.089911658 +0000
@@ -52,7 +52,7 @@
 **[FRC 5243](https://www.centrevillerobotics.org/): Aegis** <br>
 **[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>**
 **[FRC 5353](https://blogs.lcps.org/roboloco/): LoCo Raptors <br>**
-[FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
+**[FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>**
 **[FRC 5587](https://www.frc5587.org/): Titan Robotics** <br>
 **[FRC 8230](https://koibots.com/): KoiBots** <br>
 **[FRC 8726](https://frc8726.org/): CryptoHawks** <br>
```


### 2026-11-18

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-09-07 16:30:43.286362679 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-11-17 20:40:13.800249726 +0000
@@ -7,6 +7,6 @@
 
 **Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2025-26 event — our seventh — drew 18 teams from across the Chesapeake region. 
 
-With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning.
+With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning. For convenience, we've also linked the Bunnybots 2026 Field CAD [here](https://cad.onshape.com/documents/64e1f8ff99a95de30b13de3e/w/7a690c89b0554ebadbc22750/e/97f11d9359e5b923c6e6faf5?configuration=default&renderMode=0&uiState=6afcbb9e51bc5500a84df590).
 
 See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
```


### 2026-11-16

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-13 21:54:41.377172027 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-15 23:36:05.781537548 +0000
@@ -39,8 +39,8 @@
 **[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks** <br>
 **[FRC 611](https://www.saxonrobotics.org/): Saxons** <br>
 **[FRC 614](https://team614.org/): Night Hawks** <br>
-[FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
-[FRC 1599](https://atleecircuitree.weebly.com/): CircuiTree <br>
+**[FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention** <br>
+**[FRC 1599](https://atleecircuitree.weebly.com/): CircuiTree** <br>
 **[FRC 2106](https://www.team2106.org/): The Junkyard Dogs** <br>
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
```


### 2026-11-14

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-12 03:00:52.072568103 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-13 21:54:41.377172027 +0000
@@ -14,7 +14,10 @@
 <br>
 [2026 Team Update 05](https://drive.google.com/file/d/1NfKsqjZuREXQNA_bFQ950_JJdvB1-_IX/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
+[2026 Bunnybots Schedule](https://docs.google.com/document/d/1qHn4qSf-Ik0uNlEhJ2bSmxH2MPDTrJ7R2vjY6pwJIGk/edit?classes=nounderline,button,btn-block&target=_blank)
+<br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
+<br>
 
 ---
 
```


### 2026-11-12

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md /srv/robot-grav-site/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md
--- /srv/.activity-shadow/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md	2026-11-05 21:22:57.547349138 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/subteams/22._subteams-icon-menu/icon-menu.md	2026-11-12 03:07:00.446792414 +0000
@@ -6,18 +6,23 @@
     -
         icon: 'fa fa-bar-chart'
         header: 'Data Science'
-        text: 'Learn about our data science team.'
         url: /about-us/subteams/data-science
     -
         icon: 'fa fa-code'
         header: Programming
-        text: 'Learn about our programming team.'
         url: /about-us/subteams/programming
     -
         icon: 'fa fa-wrench'
         header: Mechanics
-        text: 'Learn about our mechanics team.'
         url: /about-us/subteams/mechanics
+    -
+        icon: 'fa fa-microchip'
+        header: Electronics
+        text: 'Coming soon!'
+    -
+        icon: 'fa fa-briefcase'
+        header: Business
+        text: 'Coming soon!'
 image_align: center
 text_align: center
 published: true
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-09 03:10:54.299566568 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-12 03:00:52.072568103 +0000
@@ -21,7 +21,7 @@
 ##2026 Registration
 [Team Registration - Closed Oct. 11](/bunnybots?classes=button,btn-block,disabled&target=_blank)
 <br>
-[Volunteer Registration - Closes Nov. 9](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
+[Volunteer Registration - Closed Nov. 9](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block,disabled&target=_blank)
 
 
 ---
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-10-31 05:17:58.251535939 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-11-11 06:30:14.674288355 +0000
@@ -48,8 +48,8 @@
         level: blue
         pages: /
         published: true
-        title: 'Bunnybots is on December 12th, 2026!'
-        message: 'Bunnybots is on December 12th, 2026!'
+        title: 'Bunnybots is on December 12, 2026!'
+        message: 'Bunnybots is on December 12, 2026!'
         link: bunnybots
         end_date: '2026-12-13 11:59'
         start_date: '2026-10-23 12:00'
```


### 2026-11-09

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-06 00:17:20.852518618 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-09 03:10:54.299566568 +0000
@@ -21,7 +21,7 @@
 ##2026 Registration
 [Team Registration - Closed Oct. 11](/bunnybots?classes=button,btn-block,disabled&target=_blank)
 <br>
-[Volunteer Registration - Closes Nov. 7](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
+[Volunteer Registration - Closes Nov. 9](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
 
 
 ---
```


### 2026-11-06

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/03._menu-about/icon-menu.md /srv/robot-grav-site/user/pages/02.about-us/03._menu-about/icon-menu.md
--- /srv/.activity-shadow/user/pages/02.about-us/03._menu-about/icon-menu.md	2026-10-27 20:13:58.959216480 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/03._menu-about/icon-menu.md	2026-11-06 00:02:40.630015985 +0000
@@ -14,15 +14,10 @@
         text: 'Meet our mentors.'
         url: /about-us/mentors
     -
-        icon: 'fa fa-code'
-        header: Programming
-        text: 'Learn about our programming team.'
-        url: /about-us/programming
-    -
-        icon: 'fa fa-bar-chart'
-        header: 'Data Science'
-        text: 'Learn about our data science team.'
-        url: /about-us/data-science
+        icon: 'fa fa-gears'
+        header: Subteams
+        text: 'Learn about our subteams.'
+        url: /about-us/subteams
     -
         icon: 'fa fa-history'
         header: History
Only in /srv/.activity-shadow/user/pages/02.about-us: 20.data-science
Only in /srv/.activity-shadow/user/pages/02.about-us: 21.PROGRAMMING
Only in /srv/robot-grav-site/user/pages/02.about-us: subteams
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-28 15:33:59.938745306 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-11-06 00:17:20.852518618 +0000
@@ -28,7 +28,7 @@
 
 ### Participants (24/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/28/2026 11:30 AM
+Last Updated 11/05/2026 7:00 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -42,7 +42,7 @@
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
-[FRC 4472](https://4472supernova.org/): SuperNOVA <br>
+**[FRC 4472](https://4472supernova.org/): SuperNOVA** <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
@@ -50,7 +50,7 @@
 **[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>**
 **[FRC 5353](https://blogs.lcps.org/roboloco/): LoCo Raptors <br>**
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
-[FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
+**[FRC 5587](https://www.frc5587.org/): Titan Robotics** <br>
 **[FRC 8230](https://koibots.com/): KoiBots** <br>
 **[FRC 8726](https://frc8726.org/): CryptoHawks** <br>
 **[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots** <br>
```


### 2026-11-01

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-10-30 21:43:55.020242936 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-10-31 05:17:58.251535939 +0000
@@ -55,11 +55,11 @@
         start_date: '2026-10-23 12:00'
     -
         level: green
-        pages: /
+        pages: '/,/bunnybots'
         published: true
         link: 'https://frc-449.square.site/'
-        message: 'Bunnybots T-shirts available for preorder!'
-        title: 'Bunnybots T-shirts available for preorder!'
+        message: 'Bunnybots T-shirts available for preorder until November 9!'
+        title: 'Bunnybots T-shirts available for preorder until November 9!'
         start_date: '2026-10-30 12:00'
         end_date: '2026-11-09 12:00'
 visible: false
```


### 2026-10-31

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-10-24 14:58:42.404566399 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-10-30 21:43:55.020242936 +0000
@@ -53,6 +53,15 @@
         link: bunnybots
         end_date: '2026-12-13 11:59'
         start_date: '2026-10-23 12:00'
+    -
+        level: green
+        pages: /
+        published: true
+        link: 'https://frc-449.square.site/'
+        message: 'Bunnybots T-shirts available for preorder!'
+        title: 'Bunnybots T-shirts available for preorder!'
+        start_date: '2026-10-30 12:00'
+        end_date: '2026-11-09 12:00'
 visible: false
 ---
 
```


### 2026-10-29

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-26 21:26:28.528370513 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-28 15:33:59.938745306 +0000
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (25/27 filled)
+### Participants (24/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/26/2026 5:30 PM
+Last Updated 10/28/2026 11:30 AM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -41,7 +41,6 @@
 **[FRC 2106](https://www.team2106.org/): The Junkyard Dogs** <br>
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
-[FRC 2537b](https://team2537.com/): Space RAIDers B <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
```


### 2026-10-28

```diff

user/pages
Only in /srv/robot-grav-site/user/pages/02.about-us: 22.socials
```


### 2026-10-27

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-25 03:08:40.301379679 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-26 21:26:28.528370513 +0000
@@ -28,7 +28,7 @@
 
 ### Participants (25/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/23/2026 6:30 PM
+Last Updated 10/26/2026 5:30 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -48,8 +48,8 @@
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
 **[FRC 5243](https://www.centrevillerobotics.org/): Aegis** <br>
-[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
-[FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
+**[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>**
+**[FRC 5353](https://blogs.lcps.org/roboloco/): LoCo Raptors <br>**
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
 **[FRC 8230](https://koibots.com/): KoiBots** <br>
```


### 2026-10-25

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-23 22:29:10.577479982 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-25 03:08:40.301379679 +0000
@@ -21,7 +21,7 @@
 ##2026 Registration
 [Team Registration - Closed Oct. 11](/bunnybots?classes=button,btn-block,disabled&target=_blank)
 <br>
-[Volunteer Registration - Closes Nov. 15](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
+[Volunteer Registration - Closes Nov. 7](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
 
 
 ---
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-10-23 12:49:19.088604171 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-10-24 14:58:42.404566399 +0000
@@ -47,10 +47,11 @@
     -
         level: blue
         pages: /
-        published: false
-        title: 'Bunnybots is on 12/6/2026!'
+        published: true
+        title: 'Bunnybots is on December 12th, 2026!'
+        message: 'Bunnybots is on December 12th, 2026!'
         link: bunnybots
-        end_date: '2026-12-05 11:59'
+        end_date: '2026-12-13 11:59'
         start_date: '2026-10-23 12:00'
 visible: false
 ---
```


### 2026-10-24

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-19 16:39:20.988310489 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-23 22:29:10.577479982 +0000
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (23/27 filled)
+### Participants (25/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/14/2026 10:00 PM
+Last Updated 10/23/2026 6:30 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -44,12 +44,10 @@
 [FRC 2537b](https://team2537.com/): Space RAIDers B <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
-[FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
 **[FRC 5243](https://www.centrevillerobotics.org/): Aegis** <br>
-[FRC 5243b](https://www.centrevillerobotics.org/): Aegis B <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-08-31 17:22:07.267894090 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-10-23 12:49:19.088604171 +0000
@@ -42,8 +42,16 @@
         title: 'Bunnybots team registration & volunteer registration now open!'
         message: 'Bunnybots team registration & volunteer registration now open!'
         link: bunnybots
-        end_date: ''
+        end_date: '2026-10-16 12:59'
         start_date: '2026-08-30 12:00'
+    -
+        level: blue
+        pages: /
+        published: false
+        title: 'Bunnybots is on 12/6/2026!'
+        link: bunnybots
+        end_date: '2026-12-05 11:59'
+        start_date: '2026-10-23 12:00'
 visible: false
 ---
 
```


### 2026-10-20

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-15 02:17:10.180274490 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-19 16:39:20.988310489 +0000
@@ -41,24 +41,21 @@
 **[FRC 2106](https://www.team2106.org/): The Junkyard Dogs** <br>
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
+[FRC 2537b](https://team2537.com/): Space RAIDers B <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
+[FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
 **[FRC 5243](https://www.centrevillerobotics.org/): Aegis** <br>
+[FRC 5243b](https://www.centrevillerobotics.org/): Aegis B <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
+[FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
 **[FRC 8230](https://koibots.com/): KoiBots** <br>
 **[FRC 8726](https://frc8726.org/): CryptoHawks** <br>
 **[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots** <br>
 
-Waitlist: <br>
-[FRC 2537b](https://team2537.com/): Space RAIDers B <br>
-[FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
-[FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
-[FRC 5243b](https://www.centrevillerobotics.org/): Aegis B <br>
-
-
 ---
\ No newline at end of file
```


### 2026-10-15

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-12 15:35:28.155780333 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-15 02:17:10.180274490 +0000
@@ -26,13 +26,15 @@
 
 ---
 
-### Participants (21/27 filled)
+### Participants (23/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/12/2026 11:30 AM
+Last Updated 10/14/2026 10:00 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
-[FRC 611](https://www.saxonrobotics.org/): Saxons <br>
+**[FRC 449b](/): The Blair Robot Project B** <br>
+**[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks** <br>
+**[FRC 611](https://www.saxonrobotics.org/): Saxons** <br>
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 1599](https://atleecircuitree.weebly.com/): CircuiTree <br>
@@ -44,21 +46,19 @@
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
-[FRC 5243](https://www.centrevillerobotics.org/): Aegis <br>
+**[FRC 5243](https://www.centrevillerobotics.org/): Aegis** <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
-[FRC 8230](https://koibots.com/): KoiBots <br>
-[FRC 8726](https://frc8726.org/): CryptoHawks <br>
+**[FRC 8230](https://koibots.com/): KoiBots** <br>
+**[FRC 8726](https://frc8726.org/): CryptoHawks** <br>
 **[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots** <br>
 
 Waitlist: <br>
 [FRC 2537b](https://team2537.com/): Space RAIDers B <br>
-[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
 [FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
 [FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
 [FRC 5243b](https://www.centrevillerobotics.org/): Aegis B <br>
-[FRC 449b](/): The Blair Robot Project B <br>
 
 
 ---
\ No newline at end of file
```


### 2026-10-13

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-09-07 23:27:30.654264132 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-10-12 15:44:52.285429637 +0000
@@ -9,7 +9,9 @@
 
 *Visit our [News page](/about-us/history/news) to view all news.*
 
-**September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
+**October 11:** [Blair Bunnybots](/bunnybots) 2026 team registration closed with a record high number of signups. 
+
+**September 1:** [Blair Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
 
 **August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show)
 
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-09 18:56:34.232117428 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-12 15:35:28.155780333 +0000
@@ -19,7 +19,7 @@
 ---
 
 ##2026 Registration
-[Team Registration - Closes Oct. 11](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block&target=_blank)
+[Team Registration - Closed Oct. 11](/bunnybots?classes=button,btn-block,disabled&target=_blank)
 <br>
 [Volunteer Registration - Closes Nov. 15](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
 
@@ -28,7 +28,7 @@
 
 ### Participants (21/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/9/2026 3:00 PM
+Last Updated 10/12/2026 11:30 AM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
```


### 2026-10-12

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/02._text-block-a/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/02._text-block-a/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/02._text-block-a/text.md	2026-07-17 19:45:40.441158959 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/02._text-block-a/text.md	2026-10-11 18:27:28.561831557 +0000
@@ -4,6 +4,8 @@
 image_align: right
 ---
 
-**Team 449 appreciates the many ways our sponsors back us**: monetary gifts, in-kind donations, services, technical expertise, and mentorship. These make it possible to build our robots, travel to competitions, keep membership open to any high-school student, and perform outreach in our community. Scroll down to see sponsorship packages — or reach out about building a custom partnership that meets your goals.
+**Team 449 appreciates the many ways our sponsors back us**: monetary gifts, in-kind donations, services, technical expertise, and mentorship. These make it possible to build our robots, travel to competitions, keep membership open to any high-school student, and perform outreach in our community. [Scroll down](#sponsor-us) to see sponsorship packages — or reach out about building a custom partnership that meets your goals.
+
+**Team 449 also appreciates donations**. If you'd be interested, please [jump](#donate) to the bottom of the page.
 
 <p><a class="btn-sponsor" href="mailto:blair.robot@gmail.com?subject=Interested%20in%20Sponsorship">Become a sponsor</a> <a class="btn-donate" href="https://www.paypal.com/donate/?cmd=_s-xclick&hosted_button_id=WPMD8G4P572UJ">Donate</a></p>
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md	2026-07-23 23:57:22.430419888 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md	2026-10-11 18:27:44.902470692 +0000
@@ -6,6 +6,8 @@
 menu: 'Text: Benefits levels'
 ---
 
+<span id="sponsor-us"></span>
+
 ### **Sponsorship levels**
 
 **Your name and logo will travel** with one of the region's most visible robotics programs. We can display it on our robot and team apparel at multi-day district competitions, on our Bunnybots livestream, and across the schools and community events we reach throughout the year. 
@@ -65,7 +67,7 @@
 
 ### Donations and tax information
 
-Team 449 accepts donations through the [Montgomery Blair High School Magnet Foundation, Inc.](https://www.mbhsmagnet.org/welcome-to-the-magnet-foundation), our fiscal sponsor. The Foundation is a Maryland public charity exempt from federal income tax under section 501(c)(3) of the Internal Revenue Code. Contributions to the Foundation are deductible under section 170 of the Code. The Foundation’s Employer Identification Number is 26-2790557.
+<span id="donate"></span>Team 449 accepts donations through the [Montgomery Blair High School Magnet Foundation, Inc.](https://www.mbhsmagnet.org/welcome-to-the-magnet-foundation), our fiscal sponsor. The Foundation is a Maryland public charity exempt from federal income tax under section 501(c)(3) of the Internal Revenue Code. Contributions to the Foundation are deductible under section 170 of the Code. The Foundation’s Employer Identification Number is 26-2790557.
 
 To donate online, use this [PayPal](https://www.paypal.com/donate/?cmd=_s-xclick&hosted_button_id=WPMD8G4P572UJ) link.
 
```


### 2026-10-11

```diff

user/pages
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/01._top: dsc_0724.jpg
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/01._top/hero.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/01._top/hero.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/news/01._top/hero.md	2026-09-07 23:16:10.064089076 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/news/01._top/hero.md	2026-10-10 15:02:07.672947360 +0000
@@ -3,8 +3,8 @@
 menu: Hero
 arrow: noarrow
 hero_classes: 'parallax text-light overlay-dark hero-medium'
-hero_image: a.png
-media_order: a.png
+hero_image: dsc_0724.jpg
+media_order: dsc_0724.jpg
 published: true
 ---
 
diff -ru /srv/.activity-shadow/user/pages/03.community/01._top/hero.md /srv/robot-grav-site/user/pages/03.community/01._top/hero.md
--- /srv/.activity-shadow/user/pages/03.community/01._top/hero.md	2026-07-11 02:56:58.587470138 +0000
+++ /srv/robot-grav-site/user/pages/03.community/01._top/hero.md	2026-10-10 14:53:08.255947672 +0000
@@ -1,9 +1,9 @@
 ---
 title: 'Community: Hero'
 arrow: arrow
-media_order: 'PXL_20230421_232545154.jpg, img_2949.jpg, pxl_20240208_001142072.jpg, pxl_20240208_001142072-2.jpg'
+media_order: 'image-1.jpg, PXL_20230421_232545154.jpg, img_2949.jpg, pxl_20240208_001142072.jpg, pxl_20240208_001142072-2.jpg'
 hero_classes: 'parallax text-light hero-medium'
-hero_image: pxl_20240208_001142072-2.jpg
+hero_image: image-1.jpg
 menu: Hero
 ---
 
Only in /srv/robot-grav-site/user/pages/03.community/01._top: image-1.jpg
diff -ru /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md
--- /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md	2026-09-22 14:41:36.694998646 +0000
+++ /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md	2026-10-10 14:55:13.888837656 +0000
@@ -31,6 +31,8 @@
 * Viers Mill ES
 * Montgomery Blair HS
 
+Click [here](/community/stem-nights) if you're interested in having our team at your STEM night or demonstration.
+
 ## First Lego League
 
 ### FLL Teams
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/01._top/hero.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/01._top/hero.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/01._top/hero.md	2026-09-13 17:50:53.791965365 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/01._top/hero.md	2026-10-10 14:53:50.961610032 +0000
@@ -1,7 +1,9 @@
 ---
 title: 'STEM Nights: Top'
 arrow: noarrow
+media_order: 'pxl_20240208_001142072-2.jpg, image.jpg'
 hero_classes: 'parallax text-light overlay-dark hero-fullscreen'
+hero_image: pxl_20240208_001142072-2.jpg
 ---
 
 # **STEM Nights and Demos**
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/03.community/13.stem-nights/01._top: image.jpg
Only in /srv/robot-grav-site/user/pages/03.community/13.stem-nights/01._top: pxl_20240208_001142072-2.jpg
```


### 2026-10-10

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-05 02:05:31.105933114 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-09 18:56:34.232117428 +0000
@@ -26,15 +26,16 @@
 
 ---
 
-### Participants (20/24 filled)
+### Participants (21/27 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 10/4/2026 3:45 PM
+Last Updated 10/9/2026 3:00 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
 [FRC 611](https://www.saxonrobotics.org/): Saxons <br>
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
+[FRC 1599](https://atleecircuitree.weebly.com/): CircuiTree <br>
 **[FRC 2106](https://www.team2106.org/): The Junkyard Dogs** <br>
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
```


### 2026-10-05

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-28 23:32:18.215010370 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-10-05 02:05:31.105933114 +0000
@@ -10,9 +10,9 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.4](https://drive.google.com/file/d/1hOgQtb6eBL7MQhM-CfTBUpiKeeILoKEd/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.5](https://drive.google.com/file/d/11DDjsa4vKwdf1FXBgLvVVwAEip04y7V3/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 04](https://drive.google.com/file/d/1hrjptgM_3UVSQ8_eJNKNEyREQfyjGfsP/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 05](https://drive.google.com/file/d/1NfKsqjZuREXQNA_bFQ950_JJdvB1-_IX/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (19/24 filled)
+### Participants (20/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 9/28/2026 7:30 PM
+Last Updated 10/4/2026 3:45 PM
 
 **[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -43,6 +43,7 @@
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 **[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
+[FRC 5243](https://www.centrevillerobotics.org/): Aegis <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
@@ -55,6 +56,7 @@
 [FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
 [FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
 [FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
+[FRC 5243b](https://www.centrevillerobotics.org/): Aegis B <br>
 [FRC 449b](/): The Blair Robot Project B <br>
 
 
```


### 2026-09-29

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-28 01:19:51.783004849 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-28 23:32:18.215010370 +0000
@@ -26,25 +26,26 @@
 
 ---
 
-### Participants (18/24 filled)
+### Participants (19/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 9/24/2026 9:20 AM
+Last Updated 9/28/2026 7:30 PM
 
-[FRC 321](https://robolancers.com/): RoboLancers <br> 
+**[FRC 321](https://robolancers.com/): RoboLancers** <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
 [FRC 611](https://www.saxonrobotics.org/): Saxons <br>
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
-[FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
+**[FRC 2106](https://www.team2106.org/): The Junkyard Dogs** <br>
 **[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
-[FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
+**[FRC 4821](https://cyberus4821.weebly.com/): cyberUS** <br>
 **[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
+[FRC 5587](https://www.frc5587.org/): Titan Robotics <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
 [FRC 8726](https://frc8726.org/): CryptoHawks <br>
 **[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots** <br>
```


### 2026-09-28

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-24 13:22:50.325959525 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-28 01:19:51.783004849 +0000
@@ -10,9 +10,9 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.3](https://drive.google.com/file/d/1zcgao9zO6U8OaSgmtmim-9kInFoDudd2/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.4](https://drive.google.com/file/d/1hOgQtb6eBL7MQhM-CfTBUpiKeeILoKEd/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 03](https://drive.google.com/file/d/1f_cqa_lO5aWPDILaCv_jhjnQMbv8MfY9/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 04](https://drive.google.com/file/d/1hrjptgM_3UVSQ8_eJNKNEyREQfyjGfsP/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 
```


### 2026-09-25

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-23 23:05:27.939021858 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-24 13:22:50.325959525 +0000
@@ -28,7 +28,7 @@
 
 ### Participants (18/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 9/10/2026 1:10 PM
+Last Updated 9/24/2026 9:20 AM
 
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -36,7 +36,7 @@
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
-[FRC 2377](https://www.instagram.com/frc2377/): C Company <br>
+**[FRC 2377](https://www.instagram.com/frc2377/): C Company** <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
```


### 2026-09-24

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-21 01:14:31.933266301 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-23 23:05:27.939021858 +0000
@@ -26,7 +26,7 @@
 
 ---
 
-### Participants (17/24 filled)
+### Participants (18/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
 Last Updated 9/10/2026 1:10 PM
 
@@ -36,6 +36,7 @@
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
+[FRC 2377](https://www.instagram.com/frc2377/): C Company <br>
 **[FRC 2537](https://team2537.com/): Space RAIDers** <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
```


### 2026-09-23

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md
--- /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md	2026-09-21 17:10:07.515461770 +0000
+++ /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md	2026-09-22 14:41:36.694998646 +0000
@@ -31,11 +31,13 @@
 * Viers Mill ES
 * Montgomery Blair HS
 
-## Volunteering at FRC events
-We love helping out at FIRST events! For example, we sent 10 team members to volunteer at the 2025 Battle of Baltimore, where they helped for a total of 119 hours.
+## First Lego League
+
+### FLL Teams
+We mentor FLL Teams 57535 and 76712 for middle-schoolers. [Find out more](/community/fll-team)!
 
-## FLL Tournament
-This year, our second year hosting our FIRST Lego League (FLL) Tournament (The Blazers Beltway Blast), we saw 25 teams attending and had over 60 volunteers participate, which is almost double the amount of volunteers since last year!
+### FLL Tournament
+For two years running, we have hosted an FLL tournament called The Blazers Beltway Blast. The 2025 tournament drew 25 teams. And more than 60 volunteers participated, almost double last year's amount!
 
-## FLL Teams
-We mentor FLL Teams 57535 and 76712, FIRST LEGO League teams for middle-schoolers. [Find out more](/community/fll-team)!
\ No newline at end of file
+## Volunteering at FRC events
+We love helping out at FIRST events! For example, we sent 10 team members to volunteer at the 2025 Battle of Baltimore, where they helped for a total of 119 hours.
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_summer-hero/hero.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_summer-hero/hero.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_summer-hero/hero.md	2026-08-11 20:12:28.048489177 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_summer-hero/hero.md	2026-09-22 14:43:00.474480898 +0000
@@ -2,7 +2,7 @@
 title: 'Summer Classes Hero'
 menu: Hero
 hero_image: rosy-teaching-cropped.jpg
-hero_classes: 'parallax text-light overlay-dark hero-tiny'
+hero_classes: 'parallax text-light overlay-dark hero-small'
 arrow: arrow
 ---
 
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/04._google-form-iframe/text.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/04._google-form-iframe/text.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/04._google-form-iframe/text.md	2026-09-21 17:29:53.177533644 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/04._google-form-iframe/text.md	2026-09-22 15:17:29.512424551 +0000
@@ -2,4 +2,4 @@
 title: 'STEM Nights: Google Form iframe'
 ---
 
-[iframe url="https://docs.google.com/forms/d/e/1FAIpQLSfrtwiVrz217fACR5mJBWUY5VRwjNRb7SdTAvuUwNvvBY-_WQ/viewform?embedded=true" width="100%" height="800" /]
\ No newline at end of file
+[iframe url="https://docs.google.com/forms/d/e/1FAIpQLSfrtwiVrz217fACR5mJBWUY5VRwjNRb7SdTAvuUwNvvBY-_WQ/viewform?embedded=true" width="100%" height="2100" class="form-embed" /]
\ No newline at end of file

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-09-21 17:30:31.815035739 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-09-22 15:19:17.184570994 +0000
@@ -601,3 +601,38 @@
 iframe {
     border: 0;
 }
+
+/* ---- form-embed: a full-height embedded form (Google Forms iframe) ---------
+   A cross-origin iframe cannot size itself — Google Forms does not report its
+   height to the parent — so the height is pinned tall enough to hold the whole
+   form. The point is that the PAGE scrolls, not the frame: a nested scrollbar
+   is the thing that looks unprofessional on an otherwise clean page.
+
+   Google's form card is capped at 640px wide, so the content height is flat
+   above roughly 700px and climbs below it as the card narrows and text wraps.
+   Measured 2026-09-22 (content height @ card width): 1941 @640, 1933 @630,
+   2041 @540, 2109 @432, 2257 @338. Each tier adds headroom on top, because the
+   form grows taller in its error state when a required field is missed.
+
+   Two things to know before editing:
+   - The [iframe] shortcode puts `class` on the WRAPPER div, not the iframe —
+     hence `.form-embed iframe`. It also silently drops any parameter it does
+     not know (`style`, `frameborder`), so `class` is the supported hook.
+   - Re-measure if the form gains or loses questions. Load the form's own
+     ?embedded=true URL directly and read document.scrollHeight at each width.
+   --------------------------------------------------------------------------- */
+
+.form-embed iframe {
+    display: block;   /* kills the inline-baseline gap under the frame */
+    width: 100%;
+    height: 2100px;
+    border: 0;
+}
+
+@media (max-width: 767px) {
+    .form-embed iframe { height: 2350px; }
+}
+
+@media (max-width: 480px) {
+    .form-embed iframe { height: 2700px; }
+}
Only in /srv/robot-grav-site/user/themes/mod-quark/css: custom.css.bak-20260922-151711
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig	2026-09-21 18:37:45.840923885 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig	2026-09-22 15:19:17.192571302 +0000
@@ -68,7 +68,7 @@
         {% if theme_var('spectre.exp') %}{% do assets.addCss('theme://css-compiled/spectre-exp'~compress)  %}{% endif %}
         {% if theme_var('spectre.icons') %}{%  do assets.addCss('theme://css-compiled/spectre-icons'~compress) %}{% endif %}
         {% do assets.addCss('theme://css-compiled/theme'~compress) %}
-        {% do assets.addCss('theme://css/custom.css?v=68') %}
+        {% do assets.addCss('theme://css/custom.css?v=70') %}
         {% do assets.addCss('theme://css/line-awesome.min.css') %}
     {% endblock %}
     {{ assets.css()|raw }}
```


### 2026-09-22

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md
--- /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md	2026-08-03 12:35:37.563817406 +0000
+++ /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md	2026-09-21 17:10:07.515461770 +0000
@@ -16,13 +16,13 @@
 * GBTLA Learning Academy
 * FDA Family Day
 
-## STEM Fairs
+### STEM Fairs
 We visit underserved schools throughout our community to provide students with unique, hands-on STEM experiences and education. Here are some of the schools we've visited: 
 * Rolling Terrace ES
 * Bethesda ES
 * Charles Drew ES
 
-## STEM Nights
+### STEM Nights
 STEM Nights are our schoolwide, one-night demos where we let kids drive our outreach robot, Dumbo, which was made specifically for these events! This year, we've visited these schools: 
 * Silver Creek MS
 * Tilden MS
@@ -31,8 +31,11 @@
 * Viers Mill ES
 * Montgomery Blair HS
 
+## Volunteering at FRC events
+We love helping out at FIRST events! For example, we sent 10 team members to volunteer at the 2025 Battle of Baltimore, where they helped for a total of 119 hours.
+
 ## FLL Tournament
-This year, our second year hosting our FLL Tournament (The Blazers Beltway Blast), we saw 25 teams attending and had over 60 volunteers participate, which is almost double the amount of volunteers since last year! 
+This year, our second year hosting our FIRST Lego League (FLL) Tournament (The Blazers Beltway Blast), we saw 25 teams attending and had over 60 volunteers participate, which is almost double the amount of volunteers since last year!
 
-## Volunteering
-We love helping out at FIRST events! This past year, 10 team members volunteered at the Battle of Baltimore, totalling 119 hours. 
\ No newline at end of file
+## FLL Teams
+We mentor FLL Teams 57535 and 76712, FIRST LEGO League teams for middle-schoolers. [Find out more](/community/fll-team)!
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md
--- /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-08-06 16:31:45.763918294 +0000
+++ /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-09-21 17:10:00.835202461 +0000
@@ -7,11 +7,15 @@
 
 <h2>Build robots...as a middle-schooler...with Lego!</h2>
 
-**[FIRST LEGO League](https://www.firstlegoleague.org)** is a robotics competition for middle schoolers. Watch this [video](https://www.youtube.com/watch?v=J5u-2q_K3O0) about the 2024-25 game!
+**[FIRST LEGO League](https://www.firstlegoleague.org)** is a robotics competition for middle schoolers. Under the guidance of 449 team members, students learn to build and program a robot (using [SPIKE Prime bricks](https://education.lego.com/en-us/first-lego-league/season-materials/#founders-edition-explore)) to solve real-world problems. (Watch this [video](https://youtu.be/uhZZ8O1StiQ) about the 2026-27 game.) Through this experience, they develop leadership, collaboration, and technical skills! 
 
-Since 2022, The Blair Robot Project has mentored **FLL Team 57535**. Under the guidance of 449 team members, students learn to build and program a robot (using [SPIKE Prime bricks](https://education.lego.com/en-us/first-lego-league/season-materials/#founders-edition-explore)) to solve real-world problems. Through this experience, they develop leadership, collaboration, and technical skills!
+Since 2022, we have mentored **FLL Team 57535**, “The Blair Lego Project". In 2026, we received a large number of sign-ups, so we launched a second team: **FLL Team 76712**, "The Blair Lego JV Project." This expansion allows us to welcome even more students into our program.
 
-FLL Team 57535 meets at Montgomery Blair High School (51 University Blvd E, Silver Spring, MD). The season starts in September and runs into the new year. (Just how far into the year depends on the team's performance in tournaments.) 
+Our program is now structured by grade level:
+- FLL Team 76712: Grades 5–6
+- FLL Team 57535: Grades 7–8
+
+Both teams meet at Montgomery Blair High School (51 University Blvd E, Silver Spring, MD). The FLL season starts in September and runs into the new year. (Just how far into the year depends on the team's performance in tournaments.)
 
 All students in grades 5-8 are invited to apply! Applications for each season open during summer break.
 
Only in /srv/.activity-shadow/user/pages/03.community: 06._fll
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-16 03:49:30.836290172 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-21 16:54:39.071436456 +0000
@@ -1,6 +1,6 @@
 ---
-title: 'STEM Nights: Form'
-published: true
+title: 'STEM Nights: Grav Form'
+published: false
 class: form-narrow
 form:
     name: stem-nights-form
Only in /srv/robot-grav-site/user/pages/03.community/13.stem-nights: 04._google-form-iframe
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/modular.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/modular.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/modular.md	2026-09-16 03:51:32.740917662 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/modular.md	2026-09-21 16:56:59.172872328 +0000
@@ -4,7 +4,7 @@
 body_classes: 'modular title-h1h2 header-dark'
 menu: 'STEM Nights'
 underconstruction: false
-published: false
+published: true
 onpage_menu: '0'
 content:
     items: '@self.modular'

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-09-13 18:09:44.119907546 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-09-21 17:30:31.815035739 +0000
@@ -597,3 +597,7 @@
     max-width: 1200px;
     margin: 0 auto;
 }
+
+iframe {
+    border: 0;
+}
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig	2026-09-04 19:10:22.553320838 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig	2026-09-21 18:37:45.840923885 +0000
@@ -68,7 +68,7 @@
         {% if theme_var('spectre.exp') %}{% do assets.addCss('theme://css-compiled/spectre-exp'~compress)  %}{% endif %}
         {% if theme_var('spectre.icons') %}{%  do assets.addCss('theme://css-compiled/spectre-icons'~compress) %}{% endif %}
         {% do assets.addCss('theme://css-compiled/theme'~compress) %}
-        {% do assets.addCss('theme://css/custom.css?v=67') %}
+        {% do assets.addCss('theme://css/custom.css?v=68') %}
         {% do assets.addCss('theme://css/line-awesome.min.css') %}
     {% endblock %}
     {{ assets.css()|raw }}
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/partials: base.html.twig.bak-20260921-183735
```


### 2026-09-21

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-19 02:13:41.256472919 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-21 01:14:31.933266301 +0000
@@ -10,9 +10,9 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.2](https://drive.google.com/file/d/1w2p4d9wPdnyVc9RJOUVJ8n-mPg6ncIQl/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.3](https://drive.google.com/file/d/1zcgao9zO6U8OaSgmtmim-9kInFoDudd2/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 02](https://drive.google.com/file/d/1BWHVYLMuc-QbnEUXXpTdJDy_-1bWvrld/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 03](https://drive.google.com/file/d/1f_cqa_lO5aWPDILaCv_jhjnQMbv8MfY9/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 
```


### 2026-09-20

```diff

user/pages
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._.
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._10._frc-2026
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._11._frc-2025
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._13._frc-2024
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._14._frc-2023
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._17._frc-2022
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._19._frc-2020
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._21._frc-2019
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._23._frc-2018
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._24._frc-2017
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._25._frc-2016
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._27._frc-2014
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._28._frc-2013
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._29._frc-2012
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._30._frc-2011
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._31._frc-2010
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._36._frc-2004
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._37._frc-2003
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY: ._40._frc-2000
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/10._frc-2026: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/11._frc-2025: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/13._frc-2024: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/14._frc-2023: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/17._frc-2022: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/19._frc-2020: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/21._frc-2019: ._text.md
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-05-meeting-report/item.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-05-meeting-report/item.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-05-meeting-report/item.md	2026-07-14 12:14:31.617101201 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-05-meeting-report/item.md	2026-09-19 18:59:25.838506562 +0000
@@ -13,8 +13,7 @@
 
 Since the center of mass of the robot was not half way between the two legs, one leg has to lift more of the robot's weight than the other leg. This means that the legs can't be characterized empirically, since we can't characterize both legs at once, and when we run the characterization on one leg at a time the results aren't representative of the real loads since the robot tilts. However, the legs can be characterized theoretically by calculating what the weight ratio on each one has to be. 
 
-<iframe width="560" height="315" src="https://www.youtube.com/embed/C9ND6cSGJ20" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
+[plugin:youtube](https://www.youtube.com/watch?v=C9ND6cSGJ20)
 
 ![](2015-02-05-04.JPG)
 
-
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-07-meeting-report/item.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-07-meeting-report/item.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-07-meeting-report/item.md	2026-07-14 12:14:26.024886682 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/22.history-2019-blog/2019-02-07-meeting-report/item.md	2026-09-19 18:59:48.611381449 +0000
@@ -17,7 +17,7 @@
 
 When we were using velocity PID control, we were essentially trying to tell the legs to move at the same speeds despite them having vastly different loads, which is more difficult than giving each leg a list of positions to be in at different times, which is what a motion profile is. We hope that the motion profiles will help the legs stay more synchronized as they move.
 
-<iframe width="560" height="315" src="https://www.youtube.com/embed/ABnpBGw_6X8" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
+[plugin:youtube](https://www.youtube.com/watch?v=ABnpBGw_6X8)
 
 **Cargo**
 
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/23._frc-2018: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/24._frc-2017: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/25._frc-2016: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/27._frc-2014: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/28._frc-2013: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/29._frc-2012: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/30._frc-2011: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/31._frc-2010: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/36._frc-2004: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/37._frc-2003: ._text.md
Only in /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/40._frc-2000: ._text.md
```


### 2026-09-19

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-14 02:55:22.331484620 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-19 02:13:41.256472919 +0000
@@ -46,7 +46,7 @@
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
 [FRC 8726](https://frc8726.org/): CryptoHawks <br>
-[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots <br>
+**[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots** <br>
 
 Waitlist: <br>
 [FRC 2537b](https://team2537.com/): Space RAIDers B <br>
```


### 2026-09-17

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-15 13:05:13.243822477 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-16 03:49:30.836290172 +0000
@@ -4,6 +4,7 @@
 class: form-narrow
 form:
     name: stem-nights-form
+    xhr_submit: true
     fields:
         email:
             label: Email
@@ -53,7 +54,7 @@
             type: textarea
             validate:
                 required: false
-        captcha:
+        basic-captcha:
             type: basic-captcha
             placeholder: 'Enter the characters shown.'
             label: CAPTCHA
@@ -74,13 +75,11 @@
             save:
                 fileprefix: event-request-
                 dateformat: Ymd-His
-                extension: yaml
-        -
-            sheets: true
+                extension: txt
         -
             message: "Thank you for submitting this form! We'll contact you via email about your event soon."
         -
-            display: thankyou
+            reset: true
 visible: false
 never_cache_twig: true
 ---
```


### 2026-09-16

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-15 02:14:45.474181773 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-15 13:05:13.243822477 +0000
@@ -76,6 +76,8 @@
                 dateformat: Ymd-His
                 extension: yaml
         -
+            sheets: true
+        -
             message: "Thank you for submitting this form! We'll contact you via email about your event soon."
         -
             display: thankyou
```


### 2026-09-15

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md
--- /srv/.activity-shadow/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-13 18:25:29.568414444 +0000
+++ /srv/robot-grav-site/user/pages/03.community/13.stem-nights/03._form/form.md	2026-09-15 02:14:45.474181773 +0000
@@ -77,6 +77,8 @@
                 extension: yaml
         -
             message: "Thank you for submitting this form! We'll contact you via email about your event soon."
+        -
+            display: thankyou
 visible: false
 never_cache_twig: true
 ---
```


### 2026-09-14

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/04.fll-team/modular.md /srv/robot-grav-site/user/pages/03.community/04.fll-team/modular.md
--- /srv/.activity-shadow/user/pages/03.community/04.fll-team/modular.md	2026-07-04 04:17:49.138184917 +0000
+++ /srv/robot-grav-site/user/pages/03.community/04.fll-team/modular.md	2026-09-13 17:41:46.754879997 +0000
@@ -2,7 +2,7 @@
 title: 'FLL Team: The Blair LEGO Project'
 content:
     items: '@self.modular'
-body_classes: 'modular title-h1h2 header-dark header-transparent'
+body_classes: 'modular title-h1h2 header-dark'
 menu: 'FLL Team: The Blair LEGO Project'
 underconstruction: false
 onpage_menu: '0'
Only in /srv/robot-grav-site/user/pages/03.community: 13.stem-nights
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-13 00:23:19.677612554 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-14 02:55:22.331484620 +0000
@@ -10,9 +10,9 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.1](https://drive.google.com/file/d/15q4vn-B7nUbsGcicQmGl1pQX0NZekTT8/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Game Manual v1.2](https://drive.google.com/file/d/1w2p4d9wPdnyVc9RJOUVJ8n-mPg6ncIQl/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 01](https://drive.google.com/file/d/1ehQOWog34TMopRYW9_5zHkFlGpqpm1Ol/view?classes=nounderline,button,btn-block&target=_blank)
+[2026 Team Update 02](https://drive.google.com/file/d/1BWHVYLMuc-QbnEUXXpTdJDy_-1bWvrld/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
 [Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-09-04 19:10:21.961297353 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-09-13 18:09:44.119907546 +0000
@@ -592,3 +592,8 @@
 body.no-hero #start { padding-top: 4rem; }
 
 .whats-new .news-archive-link { margin-top: 1rem; }
+
+.form-narrow {
+    max-width: 1200px;
+    margin: 0 auto;
+}
```


### 2026-09-13

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-10 17:11:03.063404059 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-13 00:23:19.677612554 +0000
@@ -36,12 +36,12 @@
 **[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
-[FRC 2537](https://team2537.com/): Space RAIDers <br>
+**[FRC 2537](https://team2537.com/): Space RAIDers** <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 [FRC 4472](https://4472supernova.org/): SuperNOVA <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 [FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
-[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders <br>
+**[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders** <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
```


### 2026-09-11

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-07 19:54:10.822720352 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-10 17:11:03.063404059 +0000
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (16/24 filled)
+### Participants (17/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 9/6/2026 6:00 PM
+Last Updated 9/10/2026 1:10 PM
 
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -38,6 +38,7 @@
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
 [FRC 2537](https://team2537.com/): Space RAIDers <br>
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
+[FRC 4472](https://4472supernova.org/): SuperNOVA <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 [FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
 [FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders <br>
@@ -51,6 +52,7 @@
 [FRC 2537b](https://team2537.com/): Space RAIDers B <br>
 [FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
 [FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
+[FRC 4472b](https://4472supernova.org/): SuperNOVA B <br>
 [FRC 449b](/): The Blair Robot Project B <br>
 
 
```


### 2026-09-08

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-09-04 15:20:22.014727104 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-09-07 23:27:30.654264132 +0000
@@ -7,26 +7,16 @@
 
 ## **What’s new**
 
+*Visit our [News page](/about-us/history/news) to view all news.*
+
 **September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
 
-**August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show) 
+**August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show)
 
 **August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
 
-
-<!-- **August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31. -->
-
-
 **July 10-12:** We participated in Philly's [RoboJawn](https://www.thebluealliance.com/event/2026paphi1), organized by Teams [321](https://robolancers.com/) and [1218](https://www.sch.org/admissions/learn/robotics)! 
 
-**June 30:** Team 449 participated in the 2026 FDA Family Day.
-
-<!--  **June 27:** Applications are open for the 2026-27 season of our FIRST LEGO League team! Apply by July 20 [here](https://forms.gle/c1Hs4XFMk3XrNnyG7)! -->
-
-**June 6:** Teams 449 and [4821](https://cyberus4821.weebly.com/) hosted [FRC Team Development Conference](https://www.instagram.com/p/DYQmhUPsiaO/), welcoming members of 10 teams from around the DMV for a [day of speakers, workshops, and networking](https://www.instagram.com/p/DZSSViBDjnk/?img_index=10).
-
-**May 31:** Team 449 participated in the KID Museum's "[Invent the Future Expo](https://kid-museum.org/programs/invent-the-future-expo/)."
-
 **May 25:** "[Blair Robotics Team Delivers Best-Ever Finish at World Championship](https://mocoshow.com/2026/05/25/blair-robotics-team-delivers-best-ever-finish-at-world-championship/)" (The MoCo Show)
 
 **April 28:** "[The Blair Robot Project Heads to FIRST Championship Again After DMV Win](https://www.sourceofthespring.com/silver-spring-news/2912014/the-blair-robot-project-heads-to-first-championship-again-after-dmv-win/)" (Source of the Spring)
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY: news
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-07-30 21:57:33.631484086 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-09-07 16:30:43.286362679 +0000
@@ -5,7 +5,7 @@
 menu: 'Text: top'
 ---
 
-**Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2025-26 event—our eighth—drew 18 teams from across the Chesapeake region. 
+**Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2025-26 event — our seventh — drew 18 teams from across the Chesapeake region. 
 
 With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning.
 
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-06 22:06:56.010153375 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-07 19:54:10.822720352 +0000
@@ -10,18 +10,18 @@
 
 [plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
-[2026 Game Manual v1.0](https://drive.google.com/file/d/1ecKHHbeJrfMThmzKpLZpavXXxBM3W5o4/view?classes=nounderline,button,btn-block)
+[2026 Game Manual v1.1](https://drive.google.com/file/d/15q4vn-B7nUbsGcicQmGl1pQX0NZekTT8/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[2026 Team Update 00](https://drive.google.com/file/d/1xIbvDgGHQ1-G7tzQGh4k4sFWWG9es5hN/view?classes=nounderline,button,btn-block)
+[2026 Team Update 01](https://drive.google.com/file/d/1ehQOWog34TMopRYW9_5zHkFlGpqpm1Ol/view?classes=nounderline,button,btn-block&target=_blank)
 <br>
-[Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block)
+[Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block&target=_blank)
 
 ---
 
 ##2026 Registration
-[Team Registration - Closes Oct. 11](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block)
+[Team Registration - Closes Oct. 11](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block&target=_blank)
 <br>
-[Volunteer Registration - Closes Nov. 15](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block)
+[Volunteer Registration - Closes Nov. 15](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block&target=_blank)
 
 
 ---
@@ -33,7 +33,7 @@
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
 [FRC 611](https://www.saxonrobotics.org/): Saxons <br>
-[FRC 614](https://team614.org/): Night Hawks <br>
+**[FRC 614](https://team614.org/): Night Hawks** <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
 [FRC 2537](https://team2537.com/): Space RAIDers <br>
```


### 2026-09-07

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-03 13:46:38.147275142 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-06 22:06:56.010153375 +0000
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (15/24 filled)
+### Participants (16/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 9/3/2026 9:45 AM
+Last Updated 9/6/2026 6:00 PM
 
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
@@ -40,6 +40,7 @@
 **[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
 **[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 [FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
+[FRC 5115](https://www.instagram.com/wheaton_knightriders5115): Knight Riders <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
```


### 2026-09-05

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-09-03 19:48:36.346245821 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-09-04 15:20:22.014727104 +0000
@@ -9,8 +9,9 @@
 
 **September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
 
-**August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
+**August 27**: "[Blair Students Spent August Weekends Teaching Free STEM Classes](https://mocoshow.com/2026/08/27/blair-students-spent-august-weekends-teaching-free-stem-classes/)" (The MoCo Show) 
 
+**August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
 
 
 <!-- **August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31. -->
@@ -20,7 +21,7 @@
 
 **June 30:** Team 449 participated in the 2026 FDA Family Day.
 
-**June 27:** Applications are open for the 2026-27 season of our FIRST LEGO League team! Apply by July 20 [here](https://forms.gle/c1Hs4XFMk3XrNnyG7)!
+<!--  **June 27:** Applications are open for the 2026-27 season of our FIRST LEGO League team! Apply by July 20 [here](https://forms.gle/c1Hs4XFMk3XrNnyG7)! -->
 
 **June 6:** Teams 449 and [4821](https://cyberus4821.weebly.com/) hosted [FRC Team Development Conference](https://www.instagram.com/p/DYQmhUPsiaO/), welcoming members of 10 teams from around the DMV for a [day of speakers, workshops, and networking](https://www.instagram.com/p/DZSSViBDjnk/?img_index=10).
 

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-09-03 20:44:11.208856705 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-09-04 19:10:21.961297353 +0000
@@ -1,13 +1,17 @@
-@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Science+Gothic:wght@100..900&display=swap');
 
-/* Header colors — red, brightens to solid on scroll.
-   header-transparent/header-dark below are set PER-PAGE via the frontmatter
-   field header.body_classes (see blueprints/default.yaml), not a global
-   theme toggle — e.g. the homepage sets both so the header starts nearly
-   invisible over the hero image and solidifies once you scroll past it.
-   Scroll detection is Quark's own site.js, which toggles a .scrolled class
-   on #header itself (not on <body> — matters if this ever gets ported to a
-   different theme whose JS toggles .scrolled somewhere else). */
+
+/* Body font — sets Inter as the inherited default for all elements.
+   Form elements (button, input, select, textarea) ignore CSS inheritance
+   in most browsers due to UA stylesheet overrides, so they need explicit
+   font-family: inherit to pick this up. */
+body {
+    font-family: "Inter", sans-serif;
+}
+
+button, input, select, textarea {
+    font-family: inherit;
+}
+
 #header {
   background: rgba(168, 0, 7, 0.84);
   color: #f0f0f0;
@@ -149,17 +153,19 @@
 }
 */
 
-h2,h3,h4,p,span,div,li {
-	font-family: "Inter", sans-serif;
+/* H2–H6: override Quark parent theme.css which sets system-ui explicitly on all headings */
+h2, h3, h4, h5, h6 {
+    font-family: "Inter", sans-serif;
 }
 
-
 /* H1 styling */
 h1 {
     font-family: "Science Gothic", sans-serif;
     /* font-family: 'BlairMdITC', sans-serif;   <-- re-enable ONLY with a webfont license */
     font-size: 50px !important;
     text-transform: uppercase;
+    -webkit-text-stroke: 1.5px rgba(0,0,0,0.55);
+    text-shadow: 0 2px 16px rgba(0,0,0,0.85), 0 1px 4px rgba(0,0,0,0.9);
 }
 
 /* Ragged-right body text — no justification */
@@ -539,3 +545,50 @@
     padding: 0 20px;
     box-sizing: border-box;
 }
+
+/* ---- press-coverage: "Recent coverage" article list ---------------------
+   Headline is the link (what a reader scans for); outlet/date/paywall sit
+   beneath as smaller supporting metadata. Same 1200px container idiom as the
+   galleries above so the module lines up with the rest of the press page.
+   ------------------------------------------------------------------------ */
+.press-coverage {
+    max-width: 1200px;
+    margin: 20px auto 0;
+    padding: 0 20px;
+    box-sizing: border-box;
+}
+.press-coverage__list { list-style: none; margin: 0; padding: 0; }
+.press-coverage__item { padding: 0.7rem 0; border-bottom: 1px solid #e5e5e5; }
+.press-coverage__item:last-child { border-bottom: 0; }
+.press-coverage__headline { display: block; font-weight: bold; }
+.press-coverage__meta { display: block; font-size: 0.85rem; color: #666; margin-top: 0.15rem; }
+.press-coverage__outlet { font-style: italic; }
+.press-coverage__date::before { content: "\00b7\00a0"; }
+/* Muted pill, not a warning colour: paywalled is useful context, not a problem. */
+.press-coverage__paywall {
+    display: inline-block;
+    margin-left: 0.4rem;
+    padding: 0 0.4em;
+    border: 1px solid #bbb;
+    border-radius: 3px;
+    font-size: 0.75rem;
+    text-transform: uppercase;
+    letter-spacing: 0.03em;
+    color: #777;
+}
+.press-coverage__note { margin-top: 1.25rem; }
+
+/* ---- no-hero: pages that skip the hero module entirely ---------------------
+   modular.html.twig's own {% block body %} never renders #body-wrapper, so
+   the stock theme's #header-fixed compensation (#body-wrapper { .header-fixed
+   & { padding-top: $header-height-large } }, in _framework.scss) never
+   reaches a modular-template page — on every OTHER page this is invisible
+   because the hero is taller than the fixed header anyway. A hero-less page
+   has nothing to push #start's content below the fixed header, so it needs
+   this restated directly. 4rem (not a fixed px value) matches the header's
+   own $header-height-large unit, which is itself fluid with the site's
+   responsive root font-size — a hardcoded px here would be wrong at some
+   viewport width. #header is 64–80px depending on viewport; 4rem tracks it. */
+body.no-hero #start { padding-top: 4rem; }
+
+.whats-new .news-archive-link { margin-top: 1rem; }
Only in /srv/robot-grav-site/user/themes/mod-quark/css: custom.css.bak-20260904-041023
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig	2026-08-13 02:56:34.668707093 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig	2026-09-04 19:10:22.553320838 +0000
@@ -23,6 +23,9 @@
     </script>
     {% endif %}
 
+    <link rel="preconnect" href="https://fonts.googleapis.com" />
+    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
+    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Science+Gothic:wght@100..900&display=swap" />
     <link rel="icon" type="image/png" href="{{ url('theme://images/favicon.png') }}" />
     <link rel="canonical" href="{{ page.url(true, true) }}" />
     {# --- Social preview: Open Graph + Twitter Card (auto from page, og-default fallback) --- #}
@@ -65,7 +68,7 @@
         {% if theme_var('spectre.exp') %}{% do assets.addCss('theme://css-compiled/spectre-exp'~compress)  %}{% endif %}
         {% if theme_var('spectre.icons') %}{%  do assets.addCss('theme://css-compiled/spectre-icons'~compress) %}{% endif %}
         {% do assets.addCss('theme://css-compiled/theme'~compress) %}
-        {% do assets.addCss('theme://css/custom.css?v=65') %}
+        {% do assets.addCss('theme://css/custom.css?v=67') %}
         {% do assets.addCss('theme://css/line-awesome.min.css') %}
     {% endblock %}
     {{ assets.css()|raw }}
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/partials: base.html.twig.bak-20260904-041023
```


### 2026-09-04

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-08-23 03:16:16.344932110 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-09-03 19:48:36.346245821 +0000
@@ -6,10 +6,16 @@
 ---
 
 ## **What’s new**
+
+**September 1:** Blair [Bunnybots](/bunnybots) 2026 [team](https://forms.gle/ZgA6n3mb3cDuFtPa7) and [volunteer registration](https://forms.gle/uoWRHr38MeXxNMQEA) are now open! 
+
 **August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
 
+
+
 <!-- **August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31. -->
 
+
 **July 10-12:** We participated in Philly's [RoboJawn](https://www.thebluealliance.com/event/2026paphi1), organized by Teams [321](https://robolancers.com/) and [1218](https://www.sch.org/admissions/learn/robotics)! 
 
 **June 30:** Team 449 participated in the 2026 FDA Family Day.
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2: brennan-2.jpg
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md	2026-08-12 04:03:56.156619998 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md	2026-09-03 20:59:39.819678633 +0000
@@ -6,6 +6,10 @@
 class: small
 features:
     -
+        image: brennan-2.jpg
+        header: 'Brennan H'
+        text: 2026-present
+    -
         image: PXL_20240404_135006029.PORTRAIT.jpg
         header: 'Oliver W'
         text: 2023-2026
diff -ru /srv/.activity-shadow/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md /srv/robot-grav-site/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md	2026-07-23 22:56:24.935348541 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md	2026-09-03 20:26:04.509637412 +0000
@@ -5,7 +5,7 @@
 arrow: noarrow
 image_align: right
 media_order: 'Team picture 2022.jpg, _MG_7947 (2).jpg, 2026-2027-leadership.png'
-published: true
+published: false
 alt: 'Team members in masks on the school stairwell'
 ---
 
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-03 01:04:32.382616994 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-03 13:46:38.147275142 +0000
@@ -26,9 +26,9 @@
 
 ---
 
-### Participants (14/24 filled)
+### Participants (15/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 8/31/2026 12:06 AM
+Last Updated 9/3/2026 9:45 AM
 
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project** <br>
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/12._msbr/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/12._msbr/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/12._msbr/text.md	2026-07-19 13:04:37.640558632 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/12._msbr/text.md	2026-09-03 03:47:09.067153920 +0000
@@ -5,6 +5,7 @@
 image_align: right
 image_height: 120
 alt: 'The Maryland Space Business Roundtable logo'
+published: true
 ---
 
 ### [The Maryland Space Business Roundtable](https://mdspace.org/)

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-08-13 02:56:29.864521998 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-09-03 20:44:11.208856705 +0000
@@ -1,3 +1,5 @@
+@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&family=Science+Gothic:wght@100..900&display=swap');
+
 /* Header colors — red, brightens to solid on scroll.
    header-transparent/header-dark below are set PER-PAGE via the frontmatter
    field header.body_classes (see blueprints/default.yaml), not a global
@@ -147,8 +149,14 @@
 }
 */
 
+h2,h3,h4,p,span,div,li {
+	font-family: "Inter", sans-serif;
+}
+
+
 /* H1 styling */
 h1 {
+    font-family: "Science Gothic", sans-serif;
     /* font-family: 'BlairMdITC', sans-serif;   <-- re-enable ONLY with a webfont license */
     font-size: 50px !important;
     text-transform: uppercase;
```


### 2026-09-03

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-01 07:19:25.245098992 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-03 01:04:32.382616994 +0000
@@ -8,7 +8,7 @@
 menu: 'Text: 2025 Bunnybots'
 ---
 
-[plugin:youtube](https://youtu.be/PjTV9dQmzv0)
+[plugin:youtube](https://youtu.be/tCpTTH4NrhY)
 
 [2026 Game Manual v1.0](https://drive.google.com/file/d/1ecKHHbeJrfMThmzKpLZpavXXxBM3W5o4/view?classes=nounderline,button,btn-block)
 <br>
@@ -37,10 +37,11 @@
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
 [FRC 2537](https://team2537.com/): Space RAIDers <br>
-[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel <br>
-[FRC 4575](https://tinmints.net/frc-4575/): Gemini <br> 
+**[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel** <br>
+**[FRC 4575](https://tinmints.net/frc-4575/): Gemini** <br> 
 [FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
 [FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
+[FRC 5549](https://www.instagram.com/team5549/): Gryphon Robotics <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
 [FRC 8726](https://frc8726.org/): CryptoHawks <br>
 [FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots <br>
```


### 2026-09-02

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-01 02:13:34.308630412 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-01 07:19:25.245098992 +0000
@@ -8,6 +8,8 @@
 menu: 'Text: 2025 Bunnybots'
 ---
 
+[plugin:youtube](https://youtu.be/PjTV9dQmzv0)
+
 [2026 Game Manual v1.0](https://drive.google.com/file/d/1ecKHHbeJrfMThmzKpLZpavXXxBM3W5o4/view?classes=nounderline,button,btn-block)
 <br>
 [2026 Team Update 00](https://drive.google.com/file/d/1xIbvDgGHQ1-G7tzQGh4k4sFWWG9es5hN/view?classes=nounderline,button,btn-block)
```


### 2026-09-01

```diff

user/pages
Only in /srv/.activity-shadow/user/pages/04.bunnybots/04._register: BlairBunnybotsTeamUpdate00.pdf
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-08-29 17:08:53.681067053 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-09-01 02:13:34.308630412 +0000
@@ -8,37 +8,46 @@
 menu: 'Text: 2025 Bunnybots'
 ---
 
-[2026 Game Manual v1.0 - Coming Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
+[2026 Game Manual v1.0](https://drive.google.com/file/d/1ecKHHbeJrfMThmzKpLZpavXXxBM3W5o4/view?classes=nounderline,button,btn-block)
+<br>
+[2026 Team Update 00](https://drive.google.com/file/d/1xIbvDgGHQ1-G7tzQGh4k4sFWWG9es5hN/view?classes=nounderline,button,btn-block)
+<br>
+[Game Piece Order Form](https://forms.gle/4miZoLy79CAwimwt6?classes=nounderline,button,btn-block)
 
 ---
 
 ##2026 Registration
-[Team Registration](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block)
+[Team Registration - Closes Oct. 11](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block)
 <br>
-[Volunteer Registration](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block)
+[Volunteer Registration - Closes Nov. 15](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block)
 
 
 ---
 
-### Participants (13/24 filled)
+### Participants (14/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
-Last Updated 8/29/2026 1:05 PM
+Last Updated 8/31/2026 12:06 AM
 
 [FRC 321](https://robolancers.com/): RoboLancers <br> 
-**[FRC 449](/): The Blair Robot Project (2 robots)** <br>
-[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
+**[FRC 449](/): The Blair Robot Project** <br>
 [FRC 611](https://www.saxonrobotics.org/): Saxons <br>
 [FRC 614](https://team614.org/): Night Hawks <br>
 [FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
 [FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
 [FRC 2537](https://team2537.com/): Space RAIDers <br>
+[FRC 3504](https://girlsofsteelrobotics.org/): Girls of Steel <br>
+[FRC 4575](https://tinmints.net/frc-4575/): Gemini <br> 
 [FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
+[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo <br>
 [FRC 8230](https://koibots.com/): KoiBots <br>
 [FRC 8726](https://frc8726.org/): CryptoHawks <br>
 [FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots <br>
 
 Waitlist: <br>
 [FRC 2537b](https://team2537.com/): Space RAIDers B <br>
+[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
+[FRC 5338b](https://blogs.lcps.org/roboloco/): RoboLoCo B <br>
+[FRC 449b](/): The Blair Robot Project B <br>
 
 
 ---
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/08.join-us/02._potential-sponsors/text.md /srv/robot-grav-site/user/pages/08.join-us/02._potential-sponsors/text.md
--- /srv/.activity-shadow/user/pages/08.join-us/02._potential-sponsors/text.md	2026-07-17 20:19:33.901280136 +0000
+++ /srv/robot-grav-site/user/pages/08.join-us/02._potential-sponsors/text.md	2026-08-31 17:34:38.673189009 +0000
@@ -11,7 +11,7 @@
 
 **What students can do:** Students can contribute through mechanical design, CAD, fabrication, programming, electronics, strategy, scouting, media, outreach, writing, awards, fundraising, and event planning. Students do not need to know which subteam they want before joining.
 
-**How to join?** We meet at [Montgomery Blair High School](https://www.google.com/maps/place/51+University+Blvd+E,+Silver+Spring,+MD+20901). Come up to Room 361 on Thursdays from 3:30 to 6:30 to meet the team and get involved. Or email us at [blair.robot@gmail.com](mailto:blair.robot@gmail.com?subject=Interested%20in%20Joining) with your name, grade, school, and areas of interest.
+**How to join?** Email us at [blair.robot@gmail.com](mailto:blair.robot@gmail.com?subject=Interested%20in%20Joining) with your name, grade, school, and areas of interest.
 
 **FOR PARENTS AND GUARDIANS:** Team meetings are held at Montgomery Blair High School. At least one adult is present at every team meeting; this may be a teacher, mentor, or team parent. Students work under the guidance of student leaders and adult mentors. New members receive training before using tools or working on technical systems, and tool use is allowed only when a safety-trained adult is present. Families should expect the time commitment to increase during the winter build season and spring competition season.
 
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-08-26 17:33:21.399108128 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-08-31 17:22:07.267894090 +0000
@@ -35,6 +35,15 @@
         message: 'Read the news coverage of our Summer Classes!'
         start_date: '2026-08-25 12:00'
         end_date: '2026-09-02 12:00'
+    -
+        level: blue
+        pages: /
+        published: true
+        title: 'Bunnybots team registration & volunteer registration now open!'
+        message: 'Bunnybots team registration & volunteer registration now open!'
+        link: bunnybots
+        end_date: ''
+        start_date: '2026-08-30 12:00'
 visible: false
 ---
 
```


### 2026-08-31

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/20.data-science/01._text/text.md /srv/robot-grav-site/user/pages/02.about-us/20.data-science/01._text/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/20.data-science/01._text/text.md	2026-08-07 02:09:13.148532842 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/20.data-science/01._text/text.md	2026-08-30 19:50:20.758412401 +0000
@@ -8,7 +8,7 @@
 Founded in 2025, the Data Science subteam is the newest addition to 449.  We inform team decisions with data, both on (Scouting & Strategy) and off  (Operations & Outreach) the field.
 In our first season, we developed **pRidge**, a new FRC performance metric detailed in our 2026 [white paper](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531). pRidge has been shown to **improve on EPA** by more than 6% in Mean Squared Error—and by 12% compared to OPR—since 2022. 
 
-We work primarily in R, creating **interactive shinyapps** for data visualization and collecting data via custom **QRScout** jsons. We strongly believe in the cultivation of a positive scouting culture and open collaboration within FRC—accordingly, all of our software is open-source. At the 2026 Chesapeake District Championship, we released our complete scouting [shinyapp](google.com/url?q=https://blair-robot-scouting2026.share.connect.posit.cloud&sa=D&source=docs&ust=1785713485382396&usg=AOvVaw0CilbPBsol9YcR11fgIGcR)—and its [code](https://github.com/blair-robot-project/scouting2026)!
+We work primarily in R, creating **interactive shinyapps** for data visualization and collecting data via custom **QRScout** jsons. We strongly believe in the cultivation of a positive scouting culture and open collaboration within FRC—accordingly, all of our software is open-source. At the 2026 Chesapeake District Championship, we released our complete scouting [shinyapp](https://blair-robot-scouting2026.share.connect.posit.cloud)—and its [code](https://github.com/blair-robot-project/scouting2026)!
 During the off-season, Data Science works on data analysis projects such as continued pRidge research, an attendance application, and a potential custom Statbotics. [Bunnybots](https://robot.mbhs.edu/bunnybots)—our off-season event that enables rookie members to experience the robotics process before the official season—also provides the Data Science team with an excellent opportunity to refine our skills and deliver easily accessible data to everyone at the event.
 
 Beyond software development, we have been frequent attendees at the [FRC Team Development Conference](https://www.instagram.com/p/DYQmhUPsiaO/), presenting on topics such as: 
```


### 2026-08-30

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-08-28 03:52:19.071745864 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-08-29 17:08:53.681067053 +0000
@@ -20,9 +20,25 @@
 
 ---
 
-### Participants
+### Participants (13/24 filled)
 Paid & Confirmed Teams in **Bold** <br>
+Last Updated 8/29/2026 1:05 PM
 
+[FRC 321](https://robolancers.com/): RoboLancers <br> 
 **[FRC 449](/): The Blair Robot Project (2 robots)** <br>
+[FRC 526](https://www.saxonrobotics.org/): Saxon Sparks <br>
+[FRC 611](https://www.saxonrobotics.org/): Saxons <br>
+[FRC 614](https://team614.org/): Night Hawks <br>
+[FRC 686](https://sites.google.com/bovineintervention.org/first-team-686): Bovine Intervention <br>
+[FRC 2106](https://www.team2106.org/): The Junkyard Dogs <br>
+[FRC 2537](https://team2537.com/): Space RAIDers <br>
+[FRC 4821](https://cyberus4821.weebly.com/): cyberUS <br>
+[FRC 8230](https://koibots.com/): KoiBots <br>
+[FRC 8726](https://frc8726.org/): CryptoHawks <br>
+[FRC 9033](https://www.instagram.com/ocebots9033/): Ocebots <br>
+
+Waitlist: <br>
+[FRC 2537b](https://team2537.com/): Space RAIDers B <br>
+
 
 ---
\ No newline at end of file
```


### 2026-08-29

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-07-30 06:11:45.489186437 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-08-28 03:52:19.071745864 +0000
@@ -13,9 +13,10 @@
 ---
 
 ##2026 Registration
+[Team Registration](https://docs.google.com/forms/d/e/1FAIpQLSfkgk8-OqHCn0Kkb3PWuOTbVPSwU9n-Bti1f_DsnDsV7jy93A/viewform?classes=button,btn-block)
+<br>
+[Volunteer Registration](https://docs.google.com/forms/d/e/1FAIpQLSc9mQ0GFSbUhTMtBpsPRvvS9Qa4n27NeFBgUxbOhKa6B4DoEw/viewform?classes=button,btn-block)
 
-[Team Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block) <br>
-[Volunteer Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
 
 ---
 
```


### 2026-08-27

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-07-31 18:06:55.363884188 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-08-26 17:33:21.399108128 +0000
@@ -26,6 +26,15 @@
         end_date: '2026-07-31 12:59'
         level: blue
         link: /community
+    -
+        level: green
+        pages: /
+        published: true
+        title: classes-article
+        link: 'https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/'
+        message: 'Read the news coverage of our Summer Classes!'
+        start_date: '2026-08-25 12:00'
+        end_date: '2026-09-02 12:00'
 visible: false
 ---
 
```


### 2026-08-24

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-08-03 15:34:29.811076241 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-08-23 03:16:16.344932110 +0000
@@ -6,7 +6,9 @@
 ---
 
 ## **What’s new**
-**August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31.
+**August 21**: "[Free STEM Classes Return for Sixth Year at Blair High School](https://www.sourceofthespring.com/silver-spring-news/2919547/free-stem-classes-return-for-sixth-year-at-blair-high-school/)" (Source of the Spring)
+
+<!-- **August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31. -->
 
 **July 10-12:** We participated in Philly's [RoboJawn](https://www.thebluealliance.com/event/2026paphi1), organized by Teams [321](https://robolancers.com/) and [1218](https://www.sch.org/admissions/learn/robotics)! 
 
```


### 2026-08-20

```diff

user/pages
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: 449-summer-classes-poster.jpg
```


### 2026-08-14

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md	2026-08-13 02:15:03.468622547 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md	2026-08-13 14:41:53.280459088 +0000
@@ -4,7 +4,7 @@
 visible: false
 sitemap:
     lastmod: '11-08-2026 11:53'
-published: false
+published: true
 ---
 
 [//]: # (CommentsGoHere)
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-press-summer/gallery-press.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-press-summer/gallery-press.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-press-summer/gallery-press.md	2026-08-13 02:14:17.630863207 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-press-summer/gallery-press.md	2026-08-13 14:42:18.793496429 +0000
@@ -15,6 +15,7 @@
         caption: 'Rosy Y., a rising sophomore, teaches a virtual Python programming class on Aug. 8, 2026—one of the free summer courses offered to K-12 students by the Blair Robot Project, a robotics team based at Montgomery Blair High School in Silver Spring, Md.'
         credit: 'Bradley Peniston'
 media_order: 'summer-classes.jpeg, cad-basics.jpeg, algebra.jpeg, python.jpeg, rosy-hands-original.jpg, rosy-quizzical-original.jpg'
+published: false
 ---
 
 [//]: # (PRESS PHOTO GALLERY — none of these notes appear on the website.)
```


### 2026-08-13

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md	2026-07-14 12:15:00.442207466 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/02.449-members-of-note/03._features2/feature-images.md	2026-08-12 04:03:56.156619998 +0000
@@ -8,28 +8,23 @@
     -
         image: PXL_20240404_135006029.PORTRAIT.jpg
         header: 'Oliver W'
-        text: 2023-present
-        url: null
+        text: 2023-2026
     -
         image: alex.jpg
         header: 'Alex H'
         text: 2021-2023
-        url: null
     -
         image: nate.jpg
         header: 'Nate K'
         text: 2017-2020
-        url: null
     -
         image: naveen.JPG
         header: 'Naveen D'
         text: 2016-2017
-        url: null
     -
         image: joshua.jpeg
         header: 'Joshua Y'
         text: 2015-2016
-        url: null
 ---
 
 ## Drivers
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md	2026-08-11 16:24:58.900333168 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_gallery-draggable-summer/gallery-draggable.md	2026-08-13 02:15:03.468622547 +0000
@@ -4,6 +4,7 @@
 visible: false
 sitemap:
     lastmod: '11-08-2026 11:53'
+published: false
 ---
 
 [//]: # (CommentsGoHere)
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: _gallery-press-summer
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_summer-classes-body/text.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_summer-classes-body/text.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/_summer-classes-body/text.md	2026-08-11 20:15:21.291280270 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/_summer-classes-body/text.md	2026-08-13 02:12:25.350554928 +0000
@@ -5,18 +5,17 @@
     lastmod: '11-08-2026 11:50'
 ---
 
-Team 449 is dedicated to giving back to our community through education. In the summertime, we offer **free weekly classes** on various STEM topics to **students in grades K-12** via Google Meet. In 2026, our team members are teaching four virtual classes that run from August 1 to 23.
+Team 449 is dedicated to giving back to our community through education. In the summertime, we offer **free weekly classes** on various STEM topics to **students in grades K-12** via Google Meet. 
 
-**Signups closed July 31**; check back next summer!
+---
 
-[_Algebra 1 Bootcamp:_](https://canva.link/pt4iaq0o51jstny) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
-<br>August 1-22, Saturdays 11 a.m.-noon 
+In 2026, our team members are teaching **four virtual classes** that run from August 1 to 23. Signups are closed, but please add yourself to our [mailing list](https://docs.google.com/forms/d/e/1FAIpQLSd_BS75odJ5SJta1uEctSGeh1FI3e-gpZXZFwKha2JXqffh-Q/viewform)!
 
-[_Python PROgramming:_](https://canva.link/547xxkg3dhrrjin) Python: general programming for complete beginners
+- [_Algebra 1 Bootcamp:_](https://canva.link/pt4iaq0o51jstny) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
+<br>August 1-22, Saturdays 11 a.m.-noon 
+- [_Python PROgramming:_](https://canva.link/547xxkg3dhrrjin) Python: general programming for complete beginners
 <br>August 1-22, Saturdays 2-3 p.m.
-
-[_CAD Basics:_](https://canva.link/b3gfysayt4yo5ju) Computer-Aided Design (CAD) Onshape for beginners
+- [_CAD Basics:_](https://canva.link/b3gfysayt4yo5ju) Computer-Aided Design (CAD) Onshape for beginners
 <br>August 2-23, Sundays 11 a.m.-noon
-
-[_Scratch Simplified:_](https://canva.link/lp7iar9pjqf36ki) Scratch: block-based visual programming for complete beginners
-<br>August 2-23, Sundays 2-3 p.m.
+- [_Scratch Simplified:_](https://canva.link/lp7iar9pjqf36ki) Scratch: block-based visual programming for complete beginners
+<br>August 2-23, Sundays 2-3 p.m.
\ No newline at end of file

user/themes/mod-quark
Only in /srv/robot-grav-site/user/themes/mod-quark/blueprints/modular: gallery-press.yaml
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-07-23 19:08:20.614767436 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-08-13 02:56:29.864521998 +0000
@@ -498,3 +498,36 @@
 .year-index p a:hover {
     text-decoration: underline;
 }
+
+/* ---- gallery-press: press-kit photo grid --------------------------------
+   Deliberately NOT styled like .lightbox-gallery (gallery-draggable), which
+   crops every thumb to a uniform 600x450 landscape tile via cropZoom. A press
+   kit ships both horizontal and vertical shots and must show each photo in its
+   true orientation, so these thumbs keep their natural aspect ratio and the
+   grid auto-fills — portraits and landscapes sit side by side at equal width
+   and differing height. .is-portrait is emitted for styling hooks only.
+   ------------------------------------------------------------------------ */
+.gallery-press__heading { font-size: 1.15rem; font-weight: 700; margin: 0 0 0.75rem; }
+.gallery-press__usage { font-style: italic; margin-bottom: 1.25rem; }
+.gallery-press__grid {
+    display: grid;
+    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
+    gap: 1.75rem 1.25rem;
+    align-items: start;
+}
+.gallery-press__item { margin: 0; }
+.gallery-press__link { display: block; }
+.gallery-press__link img { display: block; width: 100%; height: auto; }
+.gallery-press__meta { font-size: 0.85rem; line-height: 1.4; margin-top: 0.45rem; }
+.gallery-press__caption { display: block; }
+.gallery-press__credit { display: block; color: #666; }
+.gallery-press__dl { display: inline-block; margin-top: 0.3rem; font-weight: normal; font-style: italic; }
+.gallery-press__note { margin-top: 1.5rem; }
+/* Same container idiom as .lightbox-gallery / .gallery-banners above: without this the
+   grid bleeds to the viewport edge instead of lining up with the page text column. */
+.gallery-press {
+    max-width: 1200px;
+    margin: 20px auto 0;
+    padding: 0 20px;
+    box-sizing: border-box;
+}
Only in /srv/robot-grav-site/user/themes/mod-quark/css: custom.css.bak-20260812-211033
Only in /srv/robot-grav-site/user/themes/mod-quark/css: custom.css.bak-20260812-225624
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: gallery-press.html.twig
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/partials/base.html.twig	2026-07-19 14:14:27.315620048 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/partials/base.html.twig	2026-08-13 02:56:34.668707093 +0000
@@ -65,7 +65,7 @@
         {% if theme_var('spectre.exp') %}{% do assets.addCss('theme://css-compiled/spectre-exp'~compress)  %}{% endif %}
         {% if theme_var('spectre.icons') %}{%  do assets.addCss('theme://css-compiled/spectre-icons'~compress) %}{% endif %}
         {% do assets.addCss('theme://css-compiled/theme'~compress) %}
-        {% do assets.addCss('theme://css/custom.css?v=63') %}
+        {% do assets.addCss('theme://css/custom.css?v=65') %}
         {% do assets.addCss('theme://css/line-awesome.min.css') %}
     {% endblock %}
     {{ assets.css()|raw }}
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/partials: base.html.twig.bak-20260812-211033
```


### 2026-08-12

```diff

user/pages
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: _gallery-draggable-summer
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: _summer-classes-body
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: _summer-hero
Only in /srv/.activity-shadow/user/pages/03.community/07.summer-classes: default.md
Only in /srv/robot-grav-site/user/pages/03.community/07.summer-classes: modular.md
```


### 2026-08-11

```diff

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/blueprints/modular/gallery-banners.yaml /srv/robot-grav-site/user/themes/mod-quark/blueprints/modular/gallery-banners.yaml
--- /srv/.activity-shadow/user/themes/mod-quark/blueprints/modular/gallery-banners.yaml	2026-07-11 03:51:45.127251830 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/blueprints/modular/gallery-banners.yaml	2026-08-11 02:32:00.281232505 +0000
@@ -19,8 +19,8 @@
               default: "View full award history on The Blue Alliance"
             header.banner_links:
               type: list
-              label: "Per-banner links"
-              help: "Optional: make an individual banner clickable, linking to a page about that event. Leave a row's Link URL blank to leave that banner non-clickable."
+              label: "Per-banner links & alt text"
+              help: "Optional per banner, matched by filename (order-independent). Leave Link URL blank to leave that banner non-clickable. Leave Alt text blank to fall back to '<page title> award banner'."
               collapsed: true
               fields:
                 .image:
@@ -29,3 +29,6 @@
                 .url:
                   type: text
                   label: "Link URL"
+                .alt:
+                  type: text
+                  label: "Alt text"
Only in /srv/robot-grav-site/user/themes/mod-quark/blueprints/modular: gallery-banners.yaml.bak-20260810-223145
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-08-03 21:37:32.023155720 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-08-11 02:31:59.717210631 +0000
@@ -1,21 +1,23 @@
 {# Photo order = the admin Page Media panel's own drag order (native admin2 reorder, admin2 v2.0.7+ — getgrav/grav-plugin-admin2#74). Same mechanism as gallery-draggable; no separate Gallery tab needed. #}
-{# Per-banner links (page.header.banner_links) are optional and independent of order/reorder — matched to each image by filename. #}
+{# Per-banner links AND alt text (page.header.banner_links) are optional and independent of order/reorder — both matched to each image by filename, so a blank value on one banner never affects another. #}
 <div class="module gallery-banners">
     <div class="banner-row">
         {% for filename, image in page.media.images %}
             {% set banner_link = (page.header.banner_links|default([]))|filter(l => l.image == filename and l.url)|first %}
             {% set banner_alt = (page.header.banner_links|default([]))|filter(l => l.image == filename and l.alt)|first %}
             {% set alt_text = banner_alt.alt|default(page.title ~ ' award banner') %}
+            {# .height() is not a real Grav resize action - it silently falls through to a cosmetic
+               HTML height="" attribute, so the browser was downloading the full original regardless.
+               .resize(null, 400) actually shrinks the file, scaling proportionally to a 400px height
+               (Grav auto-derives width when the first arg is null). Only downscale banners taller
+               than 400 so resize() doesn't upscale/pad the smaller ones. #}
+            {% set _thumb = image.height > 400 ? image.resize(null, 400) : image %}
             <div class="banner-row__item">
                 {% if banner_link %}
-                    <a href="{{ banner_link.url }}"{{ banner_link.url starts with 'http' ? ' target="_blank" rel="noopener"' : '' }}>{{ image.height(400).html(alt_text, alt_text)|raw }}</a>
+                    <a href="{{ banner_link.url }}"{{ banner_link.url starts with 'http' ? ' target="_blank" rel="noopener"' : '' }}>{{ _thumb.html(alt_text, alt_text)|raw }}</a>
                 {% else %}
-		    {% if image %}
-			{% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
-			{% set image = image.format("jpg") %}
-			{{ image.html(alt_text, alt_text)|raw }}
-		    {% endif %}
-		{% endif %}
+                    {{ _thumb.html(alt_text, alt_text)|raw }}
+                {% endif %}
             </div>
         {% endfor %}
     </div>
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: gallery-banners.html.twig.bak-20260810-223145
```


### 2026-08-07

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/20.data-science/01._text/text.md /srv/robot-grav-site/user/pages/02.about-us/20.data-science/01._text/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/20.data-science/01._text/text.md	2026-08-03 02:22:59.902569474 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/20.data-science/01._text/text.md	2026-08-07 02:09:13.148532842 +0000
@@ -5,11 +5,10 @@
 body_classes: modular
 ---
 
-Founded in 2025, the Data Science subteam is the newest addition to 449. As a **modern adaptation of Scouting/Strategy**, we focus on applying data-driven facts to decisions during the official season and the offseason. Serving as a force multiplier, we extend the team’s analytical capabilities and expand what is possible through data.
+Founded in 2025, the Data Science subteam is the newest addition to 449.  We inform team decisions with data, both on (Scouting & Strategy) and off  (Operations & Outreach) the field.
+In our first season, we developed **pRidge**, a new FRC performance metric detailed in our 2026 [white paper](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531). pRidge has been shown to **improve on EPA** by more than 6% in Mean Squared Error—and by 12% compared to OPR—since 2022. 
 
-In our first season, we developed **pRidge**, a new FRC performance metric; read our 2026 [white paper](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531) on it. Since 2022, pRidge has been shown to **improve on EPA** by more than 6% in Mean Squared Error, and by 12% compared to OPR. If you’re intrigued, read to the end to learn more about what your experience might be like!
-
-We work primarily in R, creating **interactive shinyapps** for data visualization and collecting data via custom **QRScout** jsons. Like all 449 members, we strongly believe in the cultivation of a positive scouting culture and open collaboration within FRC—accordingly, all of our software is open-source. At the 2026 Chesapeake District Championship, we released our complete scouting [shinyapp](google.com/url?q=https://blair-robot-scouting2026.share.connect.posit.cloud&sa=D&source=docs&ust=1785713485382396&usg=AOvVaw0CilbPBsol9YcR11fgIGcR)—and its [code](https://github.com/blair-robot-project/scouting2026)!
+We work primarily in R, creating **interactive shinyapps** for data visualization and collecting data via custom **QRScout** jsons. We strongly believe in the cultivation of a positive scouting culture and open collaboration within FRC—accordingly, all of our software is open-source. At the 2026 Chesapeake District Championship, we released our complete scouting [shinyapp](google.com/url?q=https://blair-robot-scouting2026.share.connect.posit.cloud&sa=D&source=docs&ust=1785713485382396&usg=AOvVaw0CilbPBsol9YcR11fgIGcR)—and its [code](https://github.com/blair-robot-project/scouting2026)!
 During the off-season, Data Science works on data analysis projects such as continued pRidge research, an attendance application, and a potential custom Statbotics. [Bunnybots](https://robot.mbhs.edu/bunnybots)—our off-season event that enables rookie members to experience the robotics process before the official season—also provides the Data Science team with an excellent opportunity to refine our skills and deliver easily accessible data to everyone at the event.
 
 Beyond software development, we have been frequent attendees at the [FRC Team Development Conference](https://www.instagram.com/p/DYQmhUPsiaO/), presenting on topics such as: 
@@ -18,9 +17,8 @@
 
 ###**And Here We Steal ALL The Rookies**
 
-During competitions, Data Science fulfills the standard [Scouting/Strategy](https://www.firstinspires.org/hubfs/web/program/frc/resources/intro-scouting.pdf?hsLang=en) role: we collect match data, give strategy briefings, and create picklists. After **coding** that year’s scouting pipeline as data scientists, our members become strategists: we **communicate** match predictions and insights to provide a competitive edge. We operate largely outside the pits, spending most of our time in the stands waiting with bated breath (and thinking hard about strategy) as pit crew fixes the robot.
-
-As a new subteam, we are quite familiar with building people from any starting point. Members will learn basic programming, statistics, data visualization, and software development while working on projects with real competitive impact. Coding experience is not expected. By the end of the season, members will have had experience with Github, R, Shiny, and the aforementioned skills—tools applicable outside of the FRC world as well.
+During competitions, Data Science collects match data, provides strategy briefings, and creates our picklist. After **coding** that year’s scouting pipeline as *data scientists*, our members become *strategists* and **communicate** meaningful match predictions or strategic insights to provide a competitive edge. We operate largely outside the pits—instead spending most of our time in the stands—waiting with bated breath (and thinking hard about strategy) as pit crew fixes the robot.
+As a new subteam, we are quite familiar with building people from any starting point. Members learn basic programming, statistics, data visualization, and software development while working on projects with real competitive impact. Prior coding experience is not expected; by the end of the season, members will have experience with Github, R, Shiny, and the aforementioned skills—tools applicable outside of the FRC world as well.
 
 If you would like to contact the 449 Data Science team, email us (<a href="mailto:449datascience@gmail.com?subject=Hello%20from%20the%20Data%20Science%20webpage">449datascience@gmail.com</a>) or show up to a 449 meeting on Tuesday or Saturday!
 
diff -ru /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md
--- /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-08-05 18:50:07.629960749 +0000
+++ /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-08-06 16:31:45.763918294 +0000
@@ -5,16 +5,20 @@
 menu: 'Text: FLL Team'
 ---
 
-<h2> Join FLL Team 57535! </h2>
+<h2>Build robots...as a middle-schooler...with Lego!</h2>
 
-The Blair Robot Project is excited to continue mentoring FLL Team 57535 in the 2026-27 season! 
+**[FIRST LEGO League](https://www.firstlegoleague.org)** is a robotics competition for middle schoolers. Watch this [video](https://www.youtube.com/watch?v=J5u-2q_K3O0) about the 2024-25 game!
 
-All students in grades 5-8 are invited to apply. The season starts in September and runs into the new year. (Just how far into the year depends on the team's performance in early-2027 tournaments.)
+Since 2022, The Blair Robot Project has mentored **FLL Team 57535**. Under the guidance of 449 team members, students learn to build and program a robot (using [SPIKE Prime bricks](https://education.lego.com/en-us/first-lego-league/season-materials/#founders-edition-explore)) to solve real-world problems. Through this experience, they develop leadership, collaboration, and technical skills!
 
-**Find our flyer [here](/media/flyers/fll-flyer-2026/flyer.pdf).**
+FLL Team 57535 meets at Montgomery Blair High School (51 University Blvd E, Silver Spring, MD). The season starts in September and runs into the new year. (Just how far into the year depends on the team's performance in tournaments.) 
 
-**Applications are now closed.** 
+All students in grades 5-8 are invited to apply! Applications for each season open during summer break.
 
-**About FLL:** [FIRST LEGO League](https://www.firstlegoleague.org) is a robotics competition for middle schoolers. Under the guidance of 449 team members, students learn to build and program a robot ([EV3 Mindstorms](https://education.lego.com/en-us/product-resources/mindstorms-ev3/downloads/building-instructions/)) to solve real-world problems. Through this experience, they develop leadership, collaboration, and technical skills!
+---
+
+Applications for the 2026-27 season are closed, but you can review the [promo flyer](/media/flyers/fll-flyer-2026/flyer.pdf) and [application form](https://docs.google.com/forms/d/e/1FAIpQLSduyR6KhKdMNhjrHjR7hdiU7aCputt113d9-1qW8qPyVxIaZw/viewform).
+
+---
 
 Questions? Please [email us](mailto:blair.robot@gmail.com?subject=FLL%20Team%20Question)!
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md	2026-08-03 18:34:43.342754430 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md	2026-08-06 04:33:12.192059206 +0000
@@ -16,9 +16,11 @@
     description: 'Summer STEM and robotics classes from FRC Team 449, the Blair Robot Project, for students in the Montgomery Blair High School community.'
 ---
 
-### Sign up for summer classes! 
+### Free summer classes! 
 
-Team 449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1 to 23**. Hosted on Google Meet, these classes are available for **all students in grades K-12**, and will be taught by our team’s members, with a dedicated curriculum for each class. More information on each class can be found at the links below. **Signups closed July 31**.
+Team 449 is dedicated to giving back to our community through education. In the summertime, we offer **free weekly classes** on various STEM topics to **students in grades K-12** via Google Meet. In 2026, our team members are teaching four classes that run from August 1 to 23.
+
+**Signups closed July 31**; check back next summer!
 
 [_Algebra 1 Bootcamp:_](https://canva.link/pt4iaq0o51jstny) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
 <br>August 1-22, Saturdays 11 a.m.-noon 
```


### 2026-08-06

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md
--- /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-07-23 23:03:53.597078651 +0000
+++ /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-08-05 18:50:07.629960749 +0000
@@ -13,7 +13,7 @@
 
 **Find our flyer [here](/media/flyers/fll-flyer-2026/flyer.pdf).**
 
-**Find more details and the application [here](https://forms.gle/c1Hs4XFMk3XrNnyG7). Applications are open until August 1st!** 
+**Applications are now closed.** 
 
 **About FLL:** [FIRST LEGO League](https://www.firstlegoleague.org) is a robotics competition for middle schoolers. Under the guidance of 449 team members, students learn to build and program a robot ([EV3 Mindstorms](https://education.lego.com/en-us/product-resources/mindstorms-ev3/downloads/building-instructions/)) to solve real-world problems. Through this experience, they develop leadership, collaboration, and technical skills!
 
```


### 2026-08-04

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-07-28 16:29:21.513612133 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-08-03 15:34:29.811076241 +0000
@@ -6,7 +6,7 @@
 ---
 
 ## **What’s new**
-**August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups close July 31.
+**August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups closed July 31.
 
 **July 10-12:** We participated in Philly's [RoboJawn](https://www.thebluealliance.com/event/2026paphi1), organized by Teams [321](https://robolancers.com/) and [1218](https://www.sch.org/admissions/learn/robotics)! 
 
diff -ru /srv/.activity-shadow/user/pages/01.home/08._sponsors/feature-images.md /srv/robot-grav-site/user/pages/01.home/08._sponsors/feature-images.md
--- /srv/.activity-shadow/user/pages/01.home/08._sponsors/feature-images.md	2026-07-23 17:14:22.824022183 +0000
+++ /srv/robot-grav-site/user/pages/01.home/08._sponsors/feature-images.md	2026-08-03 21:44:38.459982968 +0000
@@ -8,7 +8,7 @@
     -
         image: logo-magnetFoundation.jpeg
         header: 'Montgomery Blair High School Magnet Foundation'
-        text: 'Diamond & Fiscal Sponsor '
+        text: 'Diamond & Fiscal Sponsor'
         url: 'http://www.mbhsmagnet.org'
     -
         image: dodstem-logo.jpg
diff -ru /srv/.activity-shadow/user/pages/02.about-us/03._menu-about/icon-menu.md /srv/robot-grav-site/user/pages/02.about-us/03._menu-about/icon-menu.md
--- /srv/.activity-shadow/user/pages/02.about-us/03._menu-about/icon-menu.md	2026-07-14 12:23:12.873206612 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/03._menu-about/icon-menu.md	2026-08-03 18:44:33.921600438 +0000
@@ -1,5 +1,5 @@
 ---
-title: 'About Us: Icon-menu: Leaders/Mentors/Programming'
+title: 'About Us: Icon menu'
 menu: 'Icon-menu: top'
 class: standard
 features:
@@ -19,6 +19,11 @@
         text: 'Learn about our programming team.'
         url: /about-us/programming
     -
+        icon: 'fa fa-bar-chart'
+        header: 'Data Science'
+        text: 'Learn about our data science team.'
+        url: /about-us/data-science
+    -
         icon: 'fa fa-history'
         header: History
         text: "Explore our team's history."
Only in /srv/robot-grav-site/user/pages/03.community/02._community-events: bobvolunteer.jpg
Only in /srv/.activity-shadow/user/pages/03.community/02._community-events: makerFaire.png
Only in /srv/.activity-shadow/user/pages/03.community/02._community-events: mkpcSciExpo2018-original.jpg
diff -ru /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md
--- /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md	2026-07-23 21:19:34.629289281 +0000
+++ /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md	2026-08-03 12:35:37.563817406 +0000
@@ -1,7 +1,7 @@
 ---
 title: 'Community: Text: Events, Advocacy'
 image_align: right
-media_order: 'makerFaire.png, mkpcSciExpo2018-original.jpg, stemfair.jpg, betterdemo.jpg, dumbo.jpg'
+media_order: 'stemfair.jpg, betterdemo.jpg, dumbo.jpg, tpff.jpeg, bobvolunteer.jpg'
 menu: 'Text: Community Events'
 alt: 'Team members engaging with young visitors at a community STEM outreach event'
 ---
Only in /srv/robot-grav-site/user/pages/03.community/02._community-events: tpff.jpeg
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md	2026-07-30 19:16:01.086164214 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md	2026-08-03 18:34:43.342754430 +0000
@@ -18,7 +18,7 @@
 
 ### Sign up for summer classes! 
 
-Team 449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1 to 23**. Hosted on Google Meet, these classes are available for **all students in grades K-12**, and will be taught by our team’s members, with a dedicated curriculum for each class. More information on each class can be found at the links below. **Signups are due July 31**.
+Team 449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1 to 23**. Hosted on Google Meet, these classes are available for **all students in grades K-12**, and will be taught by our team’s members, with a dedicated curriculum for each class. More information on each class can be found at the links below. **Signups closed July 31**.
 
 [_Algebra 1 Bootcamp:_](https://canva.link/pt4iaq0o51jstny) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
 <br>August 1-22, Saturdays 11 a.m.-noon 
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md	2026-07-30 04:35:44.378488399 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md	2026-08-03 21:18:39.738818575 +0000
@@ -1,13 +1,12 @@
 ---
-arrow: noarrow
 title: 'Bunnybots-2025: Hero'
 menu: Hero
-hero_classes: hero-medium
+hero_classes: 'parallax text-light hero-large overlay-dark'
+hero_image: img_5769.jpg
 published: true
+arrow: noarrow
 ---
 
-[//]: # (NEEDS REVIEW: no hero_image set. Upload a full-resolution 2025 Bunnybots photo here and set hero_image, then add back the 'parallax text-light overlay-dark hero-large' hero classes.)
-
 # **2025 Blair Bunnybots**
 
 
Only in /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/01._top: img_5769.jpg
Only in /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing: BoeingLogo_RGB-original.png
Only in /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing: BoeingLogo_RGB.png
Only in /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing: BoeingLogo_RGB.webp
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing/text.md	2026-07-19 13:04:27.704172680 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/07._boeing/text.md	2026-08-03 22:12:34.889369763 +0000
@@ -2,10 +2,10 @@
 url: 'https://www.boeing.com/'
 title: _boeing
 image_align: right
-media_order: BoeingLogo_RGB.png
+media_order: BoeingLogo_RGB.webp
 image_height: 120
 alt: 'Boeing logo'
 ---
 
 ### [Boeing](https://www.boeing.com/)
-[Gold Sponsor](/sponsor-information/sponsor-benefits#gold)
\ No newline at end of file
+[Gold Sponsor](/sponsor-information/sponsor-benefits#gold)

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-08-03 02:53:35.392208378 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-08-03 21:37:32.023155720 +0000
@@ -11,10 +11,11 @@
                     <a href="{{ banner_link.url }}"{{ banner_link.url starts with 'http' ? ' target="_blank" rel="noopener"' : '' }}>{{ image.height(400).html(alt_text, alt_text)|raw }}</a>
                 {% else %}
 		    {% if image %}
-		        {% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
-	                {{ image.height(400).html(alt_text, alt_text)|raw }}
+			{% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
+			{% set image = image.format("jpg") %}
+			{{ image.html(alt_text, alt_text)|raw }}
 		    {% endif %}
-	        {% endif %}
+		{% endif %}
             </div>
         {% endfor %}
     </div>
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig	2026-08-03 02:50:45.535834334 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig	2026-08-03 21:36:06.895785886 +0000
@@ -56,15 +56,15 @@
                         {% set image = page.media[image_name] %}
                         {% set _column_w = page.header.image_width|default(600) %}
                         {% if image %}
-			    {% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
                             {% set _ext = image.filename|split('.')|last %}
                             {% set _base = image.basename %}
                             {% set _orig = page.media[_base ~ '-original.' ~ _ext] %}
                             {% set _full = _orig ?: image %}
                             {% set _link = page.header.url ?: _full.url %}
                             {% set _hover = page.media[_base ~ '-hover.' ~ _ext] %}
+			    {% set image = image.width > 1200 ? image.resize(1200) : image %}
                             <a href="{{ _link }}" class="gallery-thumb" target="_blank" rel="noopener" title="{{ _alt }}">
-                                <img src="{{ image.url|absolute_url }}" }}
+                                <img src="{{ image.url|absolute_url }}"
                                     {% if _hover %}
                                         onpointerenter = "this.src='{{ _hover.url|absolute_url }}';"
                                         onpointerleave = "this.src='{{ image.url|absolute_url }}';"
```


### 2026-08-03

```diff

user/pages
Only in /srv/.activity-shadow/user/pages/02.about-us: 20.SCOUTING
Only in /srv/robot-grav-site/user/pages/02.about-us: 20.data-science
Only in /srv/robot-grav-site/user/pages/02.about-us: about-usignore-this
Only in /srv/.activity-shadow/user/pages/02.about-us: data-science
diff -ru /srv/.activity-shadow/user/pages/03.community/_registration/text.md /srv/robot-grav-site/user/pages/03.community/_registration/text.md
--- /srv/.activity-shadow/user/pages/03.community/_registration/text.md	2026-07-23 21:31:51.229905929 +0000
+++ /srv/robot-grav-site/user/pages/03.community/_registration/text.md	2026-08-03 00:22:13.263823970 +0000
@@ -5,7 +5,3 @@
     lastmod: '23-07-2026 17:24'
 ---
 
-
-## Register for our [FLL Team](/community/fll-team) and [summer classes](/community/summer-classes) today! 
----
-

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-07-18 03:43:15.633235429 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/gallery-banners.html.twig	2026-08-03 02:53:35.392208378 +0000
@@ -10,8 +10,11 @@
                 {% if banner_link %}
                     <a href="{{ banner_link.url }}"{{ banner_link.url starts with 'http' ? ' target="_blank" rel="noopener"' : '' }}>{{ image.height(400).html(alt_text, alt_text)|raw }}</a>
                 {% else %}
-                    {{ image.height(400).html(alt_text, alt_text)|raw }}
-                {% endif %}
+		    {% if image %}
+		        {% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
+	                {{ image.height(400).html(alt_text, alt_text)|raw }}
+		    {% endif %}
+	        {% endif %}
             </div>
         {% endfor %}
     </div>
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: gallery-banners.html.twig.bak-20260803-025220
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-31 00:00:36.239535673 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig	2026-08-03 02:50:45.535834334 +0000
@@ -56,6 +56,7 @@
                         {% set image = page.media[image_name] %}
                         {% set _column_w = page.header.image_width|default(600) %}
                         {% if image %}
+			    {% set image = img.width > 1200 ? img.resize(1200).url : img.url %}
                             {% set _ext = image.filename|split('.')|last %}
                             {% set _base = image.basename %}
                             {% set _orig = page.media[_base ~ '-original.' ~ _ext] %}
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: text.html.twig.bak-20260803-024205
```


### 2026-08-01

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/02._mission/text.md /srv/robot-grav-site/user/pages/02.about-us/02._mission/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/02._mission/text.md	2026-06-27 20:56:30.867525281 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/02._mission/text.md	2026-07-31 06:10:21.428095704 +0000
@@ -12,7 +12,7 @@
 
 By competing in FRC, we enable students to **tackle complex technical problems in a collaborative environment**. Our student-led, mentor-guided team keeps students at the forefront of decision-making, project leadership, and execution.  
 
-We also **[work in the community](/community)** to encourage youth to pursue degrees and careers in STEM. 449 members teach practical courses, create and attend outreach events, teach practical courses, mentor teams, and share their knowledge and resources in person and online.
+We also **[work in the community](/community)** to encourage youth to pursue degrees and careers in STEM. 449 members create and attend outreach events, teach practical courses, mentor teams, and share their knowledge and resources in person and online.
 
 ##About ![Logo%20Primary](Logo%20Primary.svg "Logo%20Primary")
 > _[FIRST](https://www.firstinspires.org)_ (For Inspiration and Recognition of Science and Technology) was founded in 1989 to inspire young people to be science and technology leaders and innovators. It fosters mentor-based programs that build science, engineering, and technology skills; inspire innovation; and teach self-confidence, communication, and leadership.
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/05._history-top/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/05._history-top/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/05._history-top/text.md	2026-07-14 12:15:01.230237719 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/05._history-top/text.md	2026-07-31 15:01:06.421496161 +0000
@@ -14,4 +14,4 @@
 
 FRC Team 449 first competed in **2000**, and went all the way to the National Championship. We notched our first  event win in **2004**. In **2018**, we hosted our first [Bunnybots](/bunnybots). When COVID-19 ended the **2020** season early, we started Pandemic Programming, offering a full coding curriculum taught by 449 members to K-12 students anywhere. We received a _FIRST_ Impact Award in **2021** (well, it was called Chairman’s Award back then; we’d win another in **2024**). In **2022**, we started our [_FIRST_ Lego League team](/community/fll-team) for elementary and middle schoolers. And in **2025** and **2026**, we became back-to-back winners of the _FIRST_ Chesapeake championship.
 
-Scroll down for more. And find our **[full competition history](https://www.thebluealliance.com/team/449/history)** at The Blue Alliance.
+Scroll down for year-by-year details. And find our **[full competition history](https://www.thebluealliance.com/team/449/history)** at The Blue Alliance.
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/06._historygallery-top/gallery-draggable.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/06._historygallery-top/gallery-draggable.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/06._historygallery-top/gallery-draggable.md	2026-07-14 12:14:22.480750747 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/06._historygallery-top/gallery-draggable.md	2026-07-31 15:18:22.286013817 +0000
@@ -16,4 +16,4 @@
 [//]: # (Add photos in the Page Media box below — drag them in or click to upload. They are resized automatically. Click Save.)
 [//]: # (* To set the display order, use the Page Media box's own Reorder toggle to drag photos into place. Click Save.)
 [//]: # (* To remove a photo, delete it from the Page Media box by clicking its bottom-right "x" button. Click Save.)
-2001's robot  |  Robot and crew, 2003  |  2004's robot at work  |  449's first blue banner
\ No newline at end of file
+Robot, 2001&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;Robot and crew, 2003&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;Robot at work, 2004&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;Our [first blue banner](https://www.thebluealliance.com/event/2004md), 2004
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md
--- /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md	2026-07-31 00:25:02.421136471 +0000
+++ /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md	2026-08-01 01:06:25.140596180 +0000
@@ -9,6 +9,8 @@
 
 Explore Team 449's public [GitHub repositories](https://github.com/blair-robot-project) for our robot code and tools.
 
+Explore our [Electronics Parts Reference](https://docs.google.com/spreadsheets/d/1IpaLFMFgdSNxcpry_hkP5m_wsyTGMwhZ-DhQY5H5RsU/edit?usp=drivesdk).
+
 ##Whitepapers
 
 - [Flywheel Shot Analysis: Correction and
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-07-24 16:02:55.543364247 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-07-31 18:06:55.363884188 +0000
@@ -11,19 +11,19 @@
         start_date: '08-07-2026 12:00'
         end_date: '02-08-2026 00:01'
         level: blue
-        published: 0
+        published: 1
     -
         title: 'watch the Worlds 2026 video (displays 8/2-8/28)'
         level: blue
         message: 'Have you seen the video about our trip to 2026 Worlds?'
         link: 'https://www.youtube.com/watch?v=ckc5bD1HF1M'
-        start_date: '02-08-2026 00:02'
+        start_date: '2026-08-02 01:00'
         end_date: '28-08-2026 12:00'
     -
         title: 'Summer classes signup (7/23-7/31)'
         message: 'Register for our FLL team and summer classes today!'
         start_date: ''
-        end_date: '2026-07-31 12:00'
+        end_date: '2026-07-31 12:59'
         level: blue
         link: /community
 visible: false
```


### 2026-07-31

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/03._home_top_text-2/text.md /srv/robot-grav-site/user/pages/01.home/03._home_top_text-2/text.md
--- /srv/.activity-shadow/user/pages/01.home/03._home_top_text-2/text.md	2026-07-10 18:20:19.113659252 +0000
+++ /srv/robot-grav-site/user/pages/01.home/03._home_top_text-2/text.md	2026-07-30 23:23:23.885212557 +0000
@@ -9,5 +9,5 @@
 
 <p style="text-align: center;"><strong><a href="https://www.thebluealliance.com/team/449/history">Nine Worlds appearances</a> | <a href="https://www.thebluealliance.com/team/449/history">Eight District Event victories</a>
     <br><a href="https://www.thebluealliance.com/team/449/history">23 District Awards</a></strong>, including two <strong><a href="https://www.firstinspires.org/resources/library/frc/fia-resources"><em>FIRST</em> Impact/Chairman's Awards</a></strong>
-    <br>One <a href="https://www.woodieflowers.org/">Woodie Flowers Finalist</a> | Three <a href="https://www.firstinspires.org/resources/library/frc/submitted-awards#fla">Dean's List Finalists</a>
+    <br>One <a href="https://www.woodieflowers.org/">Woodie Flowers Finalist</a> | Three <a href="https://www.firstinspires.org/resources/library/frc/submitted-awards#fla">FIRST Leadership Award Finalists</a>
     <br><br><strong>Host of the annual <a href="/bunnybots">Blair Bunnybots</a> | Mentors to <a href="/community/fll-team">FIRST LEGO League Team 57535</a></strong></p>
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/26._frc-2015/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/26._frc-2015/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/26._frc-2015/text.md	2026-07-15 07:17:03.245087017 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/26._frc-2015/text.md	2026-07-30 03:23:05.487909156 +0000
@@ -7,6 +7,7 @@
 media_order: '2015-robot-screenshot-2026-07-15-at-3-12-52-am.png, 2015-outreach-cdio743wyaeoaoc.jpeg'
 ---
 
+Read our 2015 FRC [build blog](https://blairrobotproject.wordpress.com/)!
 > **2015 FRC Game** [Recycle Rush](https://firstfrc.blob.core.windows.net/frcarchive/2015/2015-game-manual.pdf)
 
 ## Totedile
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/33._frc-2008/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/33._frc-2008/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/33._frc-2008/text.md	2026-07-15 06:32:10.690261188 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/33._frc-2008/text.md	2026-07-30 14:18:17.002216939 +0000
@@ -4,7 +4,7 @@
 menu: frc-2008
 year_bar: 2007-08
 class: year-module
-media_order: 'scissorhands.jpg, 2008-1382289165_bf7c8083f4_m.jpg, 2008-robot-2210501159_cab84bc21d.jpg'
+media_order: 'scissorhands.jpg, 2008-robot-2210501159_cab84bc21d.jpg'
 ---
 
 > **2008 FRC Game** [FIRST Overdrive](https://firstfrc.blob.core.windows.net/frcarchive/2008-game-manual.pdf)
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/33._frc-2008: text.md.bak-20260730-141653
Only in /srv/.activity-shadow/user/pages/02.about-us/21.PROGRAMMING/02._gallery-programming: gallery-draggable.md.bak-20260702-222314
diff -ru /srv/.activity-shadow/user/pages/02.about-us/21.PROGRAMMING/03._programming/text.md /srv/robot-grav-site/user/pages/02.about-us/21.PROGRAMMING/03._programming/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/21.PROGRAMMING/03._programming/text.md	2026-06-27 21:18:48.771541462 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/21.PROGRAMMING/03._programming/text.md	2026-07-31 00:03:07.653421066 +0000
@@ -5,7 +5,7 @@
 menu: 'Text: Top'
 ---
 
-Team 449 is a **leader in FRC programming.** We have pioneered **drivetrain characterization**, writing a 2017 [white paper](https://www.chiefdelphi.com/t/paper-frc-drivetrain-characterization/160915) that has become the standard for robot feedforwards. We have developed **gyroscopically stabilized drive code** and **automatic shifting**. In recent years, we have optimized our robots' movement based on detected game pieces and its current position, and we have developed features such as **auto-alignment**, making driving smooth and efficient. All this has led to **Innovation in Controls awards **in [2012](https://www.thebluealliance.com/event/2012dc#awards), [2017](https://www.thebluealliance.com/event/2017mdbet#awards), [2018](https://www.thebluealliance.com/event/2018mdedg#awards), and [2024](https://www.thebluealliance.com/event/2024mdowi#awards). 
+Team 449 is a **leader in FRC programming.** We have pioneered **drivetrain characterization**, writing a 2017 [white paper](https://www.chiefdelphi.com/t/paper-frc-drivetrain-characterization/160915) that has become the standard for robot feedforwards. We have developed **gyroscopically stabilized drive code** and **automatic shifting**. In recent years, we have optimized our robots' movement based on detected game pieces and its current position, and we have developed features such as **auto-alignment**, making driving smooth and efficient. All this has led to **Innovation in Control** awards in [2012](https://www.thebluealliance.com/event/2012dc#awards), [2017](https://www.thebluealliance.com/event/2017mdbet#awards), [2018](https://www.thebluealliance.com/event/2018mdedg#awards), and [2024](https://www.thebluealliance.com/event/2024mdowi#awards). 
 
 **Check out our code! **Here's our [Github](https://github.com/blair-robot-project). 
 
@@ -13,4 +13,4 @@
 
 During our off-season, **we teach our rookies** Kotlin and robot code through having them program our rookie [Bunnybot](/bunnybots), giving them slideshow lessons and projects that mirror a real FRC season. This allows them to be familiar with FRC code and our codebase before the season even starts. 
 
-We have also **taught programming courses to other students** of all ages. This started with Pandemic Programming in 2020, and has evolved to BlairBytes, an in-person initiative that helps students learn Java, Python, and Scratch. 
\ No newline at end of file
+We have also **[taught programming courses](/community/summer-classes) to other students** of all ages. This started with Pandemic Programming in 2020, and has evolved to BlairBytes, an in-person initiative that helps students learn Java, Python, and Scratch. 
\ No newline at end of file
Only in /srv/.activity-shadow/user/pages/03.community/04.fll-team/03._gallery-draggable-fll: gallery-draggable.md.bak-20260702-222314
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md	2026-07-28 02:39:04.004412302 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md	2026-07-30 19:16:01.086164214 +0000
@@ -26,8 +26,8 @@
 [_Python PROgramming:_](https://canva.link/547xxkg3dhrrjin) Python: general programming for complete beginners
 <br>August 1-22, Saturdays 2-3 p.m.
 
-[_CAD Basics:_](https://canva.link/lp7iar9pjqf36ki) Computer-Aided Design (CAD) Onshape for beginners
+[_CAD Basics:_](https://canva.link/b3gfysayt4yo5ju) Computer-Aided Design (CAD) Onshape for beginners
 <br>August 2-23, Sundays 11 a.m.-noon
 
-[_Scratch Simplified:_](https://canva.link/b3gfysayt4yo5ju) Scratch: block-based visual programming for complete beginners
+[_Scratch Simplified:_](https://canva.link/lp7iar9pjqf36ki) Scratch: block-based visual programming for complete beginners
 <br>August 2-23, Sundays 2-3 p.m.
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-06-27 21:01:52.788074494 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/02._bunnybots-intro/text.md	2026-07-30 21:57:33.631484086 +0000
@@ -7,4 +7,6 @@
 
 **Blair Bunnybots**, our annual off-season FRC-style event, is designed to welcome new members of teams into the _FIRST_ community and to help them develop their skills. The 3-month build season ends with a day of competition that allows new members to show off their work and have fun at an event just for them. The 2025-26 event—our eighth—drew 18 teams from across the Chesapeake region. 
 
-With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning.
\ No newline at end of file
+With Blair Bunnybots, we aim to exemplify a culture of healthy competition, kindness, and cooperation. The event embodies the spirit of [Gracious Professionalism](https://ftc-docs.firstinspires.org/en/latest/gracious_professionalism/gp.html) while recognizing the value in teamwork and community. Perhaps most importantly, in demonstrating first-hand the excitement of competition robotics, Blair Bunnybots lights and fuels a lasting passion in participating youth so they keep coming back for more robotics and STEM learning.
+
+See our 2025 Bunnybots page [here](/bunnybots/bunnybots-2025).
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-07-28 19:14:53.106376650 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-07-30 06:11:45.489186437 +0000
@@ -8,16 +8,20 @@
 menu: 'Text: 2025 Bunnybots'
 ---
 
-[Game Manual v1.0 - Coming Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
+[2026 Game Manual v1.0 - Coming Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
 
-#2026 Registration
 ---
+
+##2026 Registration
+
 [Team Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block) <br>
 [Volunteer Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
 
+---
+
 ### Participants
 Paid & Confirmed Teams in **Bold** <br>
 
-**[FRC 449](/) - The Blair Robot Project (2 robots)** <br>
+**[FRC 449](/): The Blair Robot Project (2 robots)** <br>
 
 ---
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md	2026-07-30 02:51:30.621908761 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/01._top/hero.md	2026-07-30 04:35:44.378488399 +0000
@@ -6,7 +6,7 @@
 published: true
 ---
 
-[//]: # (NEEDS REVIEW: no hero_image set. The only confirmed 2025-event photos on the server are the four 600px images in /bunnybots/_bunnybots_gallery -- too small for a hero background. The high-res photos in /bunnybots/_top are EXIF-dated 2024-12-07 and 2021-12-18, so they are NOT from this event. To finish: upload a full-resolution 2025 Bunnybots photo here and set hero_image, then add back the 'parallax text-light overlay-dark' hero classes.)
+[//]: # (NEEDS REVIEW: no hero_image set. Upload a full-resolution 2025 Bunnybots photo here and set hero_image, then add back the 'parallax text-light overlay-dark hero-large' hero classes.)
 
 # **2025 Blair Bunnybots**
 
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/02._text/text.md /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/02._text/text.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/06.bunnybots-2025/02._text/text.md	2026-07-30 03:02:56.043246748 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/06.bunnybots-2025/02._text/text.md	2026-07-30 17:44:48.904919382 +0000
@@ -6,7 +6,7 @@
 published: true
 ---
 
-[//]: # (Restored verbatim 2026-07-29 from the pre-deletion version of /bunnybots/_register, EXCEPT for 5 participant links: FRC 5115, 5338, 5549, 8726 and 9033 originally pointed at team sites that are now dead -- wheatonrobotics.com, team5338.org, frc5549.org, cryptohawks8726.com all NXDOMAIN, ocebots.com fails TLS -- and were swapped for thebluealliance.com/team/NNNN on 2026-07-29, matching the pattern already used for 2988, 5353 and 8230. All 5 team numbers and nicknames were verified against the TBA API v3 first. See CHANGELOG.)
+[//]: # (Restored verbatim 2026-07-29 from the pre-deletion version of /bunnybots/_register. Some missing team websites updated; others replaced with TBA profiles.)
 
 ## 2025 Bunnybots 
 [plugin:youtube](https://youtu.be/8z1tBnxV6zw)
@@ -28,13 +28,13 @@
 [FRC 4821](https://cyberus4821.weebly.com/): CyberUs<br>
 [FRC 5115](https://www.thebluealliance.com/team/5115): Knight Riders<br>
 [FRC 5243](https://centrevillerobotics.com/aegis-robotics): AEGIS<br>
-[FRC 5338](https://www.thebluealliance.com/team/5338): RoboLoCo<br>
-[FRC 5353](https://www.thebluealliance.com/team/5353): ACL Raptors<br>
-[FRC 5549](https://www.thebluealliance.com/team/5549): Gryphon Robotics<br>
+[FRC 5338](https://blogs.lcps.org/roboloco/): RoboLoCo<br>
+[FRC 5353](https://blogs.lcps.org/roboloco/): ACL Raptors<br>
+[FRC 5549](https://frc5549.squarespace.com/): Gryphon Robotics<br>
 [FRC 5587](https://www.frc5587.org/): Titan Robotics<br>
-[FRC 8230](https://www.thebluealliance.com/team/8230): KoiBots<br>
+[FRC 8230](https://koibots.com/): KoiBots<br>
 [FRC 8592](https://frc8592.novalabsrobotics.org/): Newton Squared<br>
-[FRC 8726](https://www.thebluealliance.com/team/8726): CryptoHawks<br>
+[FRC 8726](https://frc8726.org/index.html): CryptoHawks<br>
 [FRC 9033](https://www.thebluealliance.com/team/9033): Ocebots
 
 ---
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md
--- /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md	2026-07-23 22:54:26.238731005 +0000
+++ /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md	2026-07-31 00:25:02.421136471 +0000
@@ -5,8 +5,20 @@
 menu: 'Text: top'
 ---
 
+##Code and tools
+
 Explore Team 449's public [GitHub repositories](https://github.com/blair-robot-project) for our robot code and tools.
 
-Read our [2026 Flywheel Calculations Whitepaper](/media/whitepapers/2026/flywheel-calculations-latest.pdf).
+##Whitepapers
 
-Read the [whitepaper written by our Data Science team](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531) on pRidge.
\ No newline at end of file
+- [Flywheel Shot Analysis: Correction and
+Extension](https://www.chiefdelphi.com/t/flywheel-shot-analysis-correction-and-extension/520270), [PDF](/media/whitepapers/2026/flywheel-calculations-latest.pdf) (Rafi Pedersen, 2026)
+- [Introducing Prior Ridge: Regularization for FRC Rating](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531) (Data Science Team, 2026)
+- [PSA: Your Motor Curves Are Still Wrong (A Correction To A Whitepaper About Current Limits)](https://www.chiefdelphi.com/t/psa-your-motor-curves-are-still-wrong-a-correction-to-a-whitepaper-about-current-limits/504706) (Rafi Pedersen, 2025)
+- [Trapezoidal-Exponential Motion Profiling](https://www.chiefdelphi.com/t/whitepaper-trapezoidal-exponential-motion-profiling/443468) (Rafi Pedersen, 2023)
+- [Two Jointed Arm Dynamics](https://www.chiefdelphi.com/t/whitepaper-two-jointed-arm-dynamics/423060) (Rafi Pedersen, 2023)
+- [Swerve Drive Skew and Second Order Kinematics](https://www.chiefdelphi.com/t/whitepaper-swerve-drive-skew-and-second-order-kinematics/416964) (Rafi Pedersen, 2022)
+- [Drivetrain Simulation using Characterization Constants](https://www.chiefdelphi.com/t/drivetrain-simulation-using-characterization-constants/369088) (Rafi Pedersen, 2020)
+- [Presenting the YamlBot Framework and Team 449’s Steamworks Code](https://www.chiefdelphi.com/t/presenting-the-yamlbot-framework-and-team-449s-steamworks-code/160276) (Programming Team, 2017)
+- [FRC Drivetrain Characterization](https://www.chiefdelphi.com/t/paper-frc-drivetrain-characterization/160915) (Noah Gleason and Eli Barnett, 2017).
+    - Cited in WPILib's [official FRC documentation](https://docs.wpilib.org/en/2020/docs/software/wpilib-tools/robot-characterization/introduction.html) as the reference for the motor feedforward equation behind the robot characterization toolsuite, the predecessor of today's [SysId](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/system-identification/introduction.html) tool.
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/08._genehaas/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/08._genehaas/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/08._genehaas/text.md	2026-07-19 13:04:31.000300708 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/08._genehaas/text.md	2026-07-30 22:14:02.342136512 +0000
@@ -2,11 +2,11 @@
 url: 'https://ghf-inc.com/'
 title: _haas
 image_align: right
-media_order: 'GHF.png?'
+media_order: GHF.png
 published: true
 image_height: 120
 alt: 'Gene Haas Foundation logo'
 ---
 
-### [Gene Haas Foundation](https://ghf-inc.com/)
+### [Gene Haas Foundation](https://www.ghaasfoundation.org/)
 [Gold Sponsor](/sponsor-information/sponsor-benefits#gold)
\ No newline at end of file

user/themes/mod-quark
Only in /srv/.activity-shadow/user/themes/mod-quark/blueprints/modular: gallery-draggable.yaml.bak-20260702-222314
Only in /srv/.activity-shadow/user/themes/mod-quark/templates/modular: gallery-draggable.html.twig.bak-20260702-222314
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-29 16:59:18.045882862 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-31 00:00:36.239535673 +0000
@@ -50,23 +50,27 @@
             <div class="column col-6 col-md-12">
                 {% if image %}
                     {% set _alt = page.header.alt|default(page.header.title) %}
-                    {% for image_name in page.header.media_order|split(',') %}
+                    {% set _names = page.header.media_order ? page.header.media_order|split(',') : page.media.images|keys %}
+                    {% for image_name in _names %}
                         {% set image_name = image_name|trim %}
                         {% set image = page.media[image_name] %}
-                        {% set _ext = image.filename|split('.')|last %}
-                        {% set _base = image.basename %}
-                        {% set _orig = page.media[_base ~ '-original.' ~ _ext] %}
-                        {% set _full = _orig ?: image %}
-                        {% set _link = page.header.url ?: _full.url %}
-                        {% set _hover = page.media[_base ~ '-hover.' ~ _ext] %}
-                        <a href="{{ _link }}" class="gallery-thumb" target="_blank" rel="noopener" title="{{ _alt }}">
-                            <img src="{{ image.url|absolute_url }}"
-                                {% if _hover %}
-                                    onpointerenter = "this.src='{{ _hover.url|absolute_url }}';"
-                                    onpointerleave = "this.src='{{ image.url|absolute_url }}';"
-                                {% endif %}
-                                alt = "{{ _alt }}">
-                        </a>
+                        {% set _column_w = page.header.image_width|default(600) %}
+                        {% if image %}
+                            {% set _ext = image.filename|split('.')|last %}
+                            {% set _base = image.basename %}
+                            {% set _orig = page.media[_base ~ '-original.' ~ _ext] %}
+                            {% set _full = _orig ?: image %}
+                            {% set _link = page.header.url ?: _full.url %}
+                            {% set _hover = page.media[_base ~ '-hover.' ~ _ext] %}
+                            <a href="{{ _link }}" class="gallery-thumb" target="_blank" rel="noopener" title="{{ _alt }}">
+                                <img src="{{ image.url|absolute_url }}" }}
+                                    {% if _hover %}
+                                        onpointerenter = "this.src='{{ _hover.url|absolute_url }}';"
+                                        onpointerleave = "this.src='{{ image.url|absolute_url }}';"
+                                    {% endif %}
+                                    alt = "{{ _alt }}">
+                            </a>
+                        {% endif %}
                     {% endfor %}
                 {% endif %}
             </div>
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: text.html.twig.bak-20260730-141132
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: text.html.twig.bak-20260730-141653
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: text.html.twig.bak-20260730-214357
```


### 2026-07-30

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/08._history-jump-index/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/08._history-jump-index/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/08._history-jump-index/text.md	2026-07-14 12:14:48.137735130 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/08._history-jump-index/text.md	2026-07-29 17:18:31.926975661 +0000
@@ -5,4 +5,4 @@
 class: year-index
 ---
 
-[1999](#history-1999) | [1999-00](#frc-2000) | [2000-01](#frc-2001) | [2001-02](#frc-2002) | [2002-03](#frc-2003) | [2003-04](#frc-2004) | [2005-06](#frc-2006) | [2006-07](#frc-2007) | [2007-08](#frc-2008) | [2008-09](#frc-2009) | [2009-10](#frc-2010) | [2010-11](#frc-2011) | [2011-12](#frc-2012) | [2012-13](#frc-2013) | [2013-14](#frc-2014) | [2014-15](#frc-2015) | [2015-16](#frc-2016) | [2016-17](#frc-2017) | [2017-18](#frc-2018) | [2018-19](#frc-2019) | [2019-20](#frc-2020) | [2021-22](#frc-2022) | [2022-23](#frc-2023) | [2023-24](#frc-2024) | [2024-25](#frc-2025) | [2025-26](#frc-2026)
\ No newline at end of file
+[2025-26](#frc-2026) | [2024-25](#frc-2025) | [2023-24](#frc-2024) | [2022-23](#frc-2023) | [2021-22](#frc-2022) | [2019-20](#frc-2020) | [2018-19](#frc-2019) | [2017-18](#frc-2018) | [2016-17](#frc-2017) | [2015-16](#frc-2016) | [2014-15](#frc-2015) | [2013-14](#frc-2014) | [2012-13](#frc-2013) | [2011-12](#frc-2012) | [2010-11](#frc-2011) | [2009-10](#frc-2010) | [2008-09](#frc-2009) | [2007-08](#frc-2008) | [2006-07](#frc-2007) | [2005-06](#frc-2006) | [2003-04](#frc-2004) | [2002-03](#frc-2003) | [2001-02](#frc-2002) | [2000-01](#frc-2001) | [1999-00](#frc-2000) | [1999](#history-1999)
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/10._frc-2026/text.md /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/17.HISTORY/10._frc-2026/text.md	2026-07-23 16:48:33.783743174 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026/text.md	2026-07-29 16:38:24.152836751 +0000
@@ -7,7 +7,7 @@
 menu: frc-2026
 year_bar: 2025-26
 class: year-module
-media_order: 'screenshot-2026-07-12-at-11-43-11-pm.png, img_7565.jpeg, 449-2026-group.jpg'
+media_order: 'tumbleweed_1.jpg, img_7565.jpeg, 449-2026-group.jpg'
 image_height: 100
 ---
 
@@ -19,8 +19,6 @@
 
 Tumbleweed has a horizontally extending hopper, a double shooter, and can drive under the trench.
 
-[//]: # (NEEDS REVIEW: this page's only photo is a screenshot file, not a proper robot photo -- worth replacing with an actual photo when one is available)
-
 > **Record** 49-15-0 (W-L-T) in official play
 
 > **CHS District - Alexandria VA** [Rank 7](https://www.thebluealliance.com/event/2026vaale), 11-5-0, [FIRST Leadership Award Semi-Finalist](https://www.thebluealliance.com/event/2026vaale#awards) (Allison Z)
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover-0.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover-1.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover-2.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover-3.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover-orig.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1-hover.jpg
Only in /srv/robot-grav-site/user/pages/02.about-us/17.HISTORY/10._frc-2026: tumbleweed_1.jpg
Only in /srv/robot-grav-site/user/pages/04.bunnybots: 06.bunnybots-2025

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-23 23:51:12.179984913 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-29 16:59:18.045882862 +0000
@@ -50,13 +50,23 @@
             <div class="column col-6 col-md-12">
                 {% if image %}
                     {% set _alt = page.header.alt|default(page.header.title) %}
-                    {% for image in page.media.images %}
-                        {% set _ext = image.basename|split('.')|last %}
-                        {% set _base = image.basename|slice(0, image.basename|length - _ext|length - 1) %}
+                    {% for image_name in page.header.media_order|split(',') %}
+                        {% set image_name = image_name|trim %}
+                        {% set image = page.media[image_name] %}
+                        {% set _ext = image.filename|split('.')|last %}
+                        {% set _base = image.basename %}
                         {% set _orig = page.media[_base ~ '-original.' ~ _ext] %}
                         {% set _full = _orig ?: image %}
                         {% set _link = page.header.url ?: _full.url %}
-                        <a href="{{ _link }}" class="gallery-thumb" target="_blank" rel="noopener" title="{{ _alt }}">{{ image.html(_alt, _alt)|raw }}</a>
+                        {% set _hover = page.media[_base ~ '-hover.' ~ _ext] %}
+                        <a href="{{ _link }}" class="gallery-thumb" target="_blank" rel="noopener" title="{{ _alt }}">
+                            <img src="{{ image.url|absolute_url }}"
+                                {% if _hover %}
+                                    onpointerenter = "this.src='{{ _hover.url|absolute_url }}';"
+                                    onpointerleave = "this.src='{{ image.url|absolute_url }}';"
+                                {% endif %}
+                                alt = "{{ _alt }}">
+                        </a>
                     {% endfor %}
                 {% endif %}
             </div>
```


### 2026-07-29

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/01.home/06._about/text.md /srv/robot-grav-site/user/pages/01.home/06._about/text.md
--- /srv/.activity-shadow/user/pages/01.home/06._about/text.md	2026-07-14 14:26:27.637527924 +0000
+++ /srv/robot-grav-site/user/pages/01.home/06._about/text.md	2026-07-28 16:29:21.513612133 +0000
@@ -6,8 +6,12 @@
 ---
 
 ## **What’s new**
+**August 1:** Our annual [summer classes](https://robot.mbhs.edu/community/summer-classes) start, free to students in grades K-12. Signups close July 31.
+
 **July 10-12:** We participated in Philly's [RoboJawn](https://www.thebluealliance.com/event/2026paphi1), organized by Teams [321](https://robolancers.com/) and [1218](https://www.sch.org/admissions/learn/robotics)! 
 
+**June 30:** Team 449 participated in the 2026 FDA Family Day.
+
 **June 27:** Applications are open for the 2026-27 season of our FIRST LEGO League team! Apply by July 20 [here](https://forms.gle/c1Hs4XFMk3XrNnyG7)!
 
 **June 6:** Teams 449 and [4821](https://cyberus4821.weebly.com/) hosted [FRC Team Development Conference](https://www.instagram.com/p/DYQmhUPsiaO/), welcoming members of 10 teams from around the DMV for a [day of speakers, workshops, and networking](https://www.instagram.com/p/DZSSViBDjnk/?img_index=10).
Only in /srv/robot-grav-site/user/pages/02.about-us: data-science
diff -ru /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md
--- /srv/.activity-shadow/user/pages/04.bunnybots/04._register/icon-menu.md	2026-06-27 21:02:33.177648728 +0000
+++ /srv/robot-grav-site/user/pages/04.bunnybots/04._register/icon-menu.md	2026-07-28 19:14:53.106376650 +0000
@@ -1,5 +1,5 @@
 ---
-title: 'Bunnybots: Text: 2025 Bunnybots'
+title: 'Bunnybots: Text: Registration'
 media_order: 'BlairBunnybots2025GameManualv1.pdf,BlairBunnybotsTeamUpdate00.pdf'
 published: true
 class: small
@@ -8,33 +8,16 @@
 menu: 'Text: 2025 Bunnybots'
 ---
 
-## 2025 Bunnybots 
-[plugin:youtube](https://youtu.be/8z1tBnxV6zw)
+[Game Manual v1.0 - Coming Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
 
-For the 2025 season, 449 sought to design a game that would teach skills particularly desired by _FIRST_ Chesapeake teams, so we asked prospective participants to suggest skills to focus on. The game rules were released on September 1, and team registration closed on November 1.
-
-[Game Manual v1.2](https://drive.google.com/file/d/1D44qccFE0jz7-Ch-WYBXTt9G4z2JJTo3/view) (Updated 11/1/2025. See Revision History section for Team Update 02)
-
-[Bunnybots Shinyapp](https://mitchell-ghosty33.shinyapps.io/bunnybots_scouting_2025_shinyapp/): (Updated to Match 15. The data presented in the app should not be taken as true; quite a few inaccuracies skew results.)
+#2026 Registration
+---
+[Team Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block) <br>
+[Volunteer Registration - Opening Soon](/bunnybots?classes=nounderline,disabled,button,btn-block)
 
 ### Participants
-**FRC 449 - The Blair Robot Project (2 robots)** <br>
-[FRC 611](https://www.saxonrobotics.org/): Saxons (2 robots)<br>
-[FRC 686](https://bovineintervention.org/): Bovine Intervention<br>
-[FRC 1915](https://www.mckinleyfirebirds.com/): Firebird Robotics<br>
-[FRC 2537](https://team2537.com/): Space RAIDers<br>
-[FRC 2988](https://www.thebluealliance.com/team/2988): RoboRiot<br>
-[FRC 4638](https://jagbots4638.com/): Jagbots<br>
-[FRC 4821](https://cyberus4821.weebly.com/): CyberUs<br>
-[FRC 5115](https://www.wheatonrobotics.com/): Knight Riders<br>
-[FRC 5243](https://centrevillerobotics.com/aegis-robotics): AEGIS<br>
-[FRC 5338](https://www.team5338.org/): RoboLoCo<br>
-[FRC 5353](https://www.thebluealliance.com/team/5353): ACL Raptors<br>
-[FRC 5549](https://www.frc5549.org/): Gryphon Robotics<br>
-[FRC 5587](https://www.frc5587.org/): Titan Robotics<br>
-[FRC 8230](https://www.thebluealliance.com/team/8230): KoiBots<br>
-[FRC 8592](https://frc8592.novalabsrobotics.org/): Newton Squared<br>
-[FRC 8726](https://www.cryptohawks8726.com/): CryptoHawks<br>
-[FRC 9033](https://ocebots.com): Ocebots
+Paid & Confirmed Teams in **Bold** <br>
+
+**[FRC 449](/) - The Blair Robot Project (2 robots)** <br>
 
 ---
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS: 05._dowstem
Only in /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS: 05._google
```


### 2026-07-28

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md	2026-07-24 00:54:24.575159160 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md	2026-07-28 02:39:04.004412302 +0000
@@ -20,14 +20,14 @@
 
 Team 449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1 to 23**. Hosted on Google Meet, these classes are available for **all students in grades K-12**, and will be taught by our team’s members, with a dedicated curriculum for each class. More information on each class can be found at the links below. **Signups are due July 31**.
 
-[_Algebra 1 Bootcamp:_](https://docs.google.com/forms/d/e/1FAIpQLScYXokYeYmHDFhwBQyKfj44WqlBLTYRyFjrRuAmBQncw33vKg/viewform) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
+[_Algebra 1 Bootcamp:_](https://canva.link/pt4iaq0o51jstny) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
 <br>August 1-22, Saturdays 11 a.m.-noon 
 
-[_Python PROgramming:_](https://docs.google.com/forms/d/e/1FAIpQLSeuM5_z1_L32aykdMXssF83LMSMWI2RZ_rc256pWCCeD8RfDw/viewform) Python: general programming for complete beginners
+[_Python PROgramming:_](https://canva.link/547xxkg3dhrrjin) Python: general programming for complete beginners
 <br>August 1-22, Saturdays 2-3 p.m.
 
-[_CAD Basics:_](https://docs.google.com/forms/d/e/1FAIpQLSd-AFnm7gSYDcH8MFdhobilZ9QoSqVfI3Otv11_56Upcj2slg/viewform) Computer-Aided Design (CAD) Onshape for beginners
+[_CAD Basics:_](https://canva.link/lp7iar9pjqf36ki) Computer-Aided Design (CAD) Onshape for beginners
 <br>August 2-23, Sundays 11 a.m.-noon
 
-[_Scratch Simplified:_](https://docs.google.com/forms/d/e/1FAIpQLSfXfMJhcCq6bfMVrPZh2OwJE5TbCmXtrx8e0-lxEV0FlkV0qA/viewform) Scratch: block-based visual programming for complete beginners
+[_Scratch Simplified:_](https://canva.link/b3gfysayt4yo5ju) Scratch: block-based visual programming for complete beginners
 <br>August 2-23, Sundays 2-3 p.m.
\ No newline at end of file
```


### 2026-07-27

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/20.SCOUTING/modular.md /srv/robot-grav-site/user/pages/02.about-us/20.SCOUTING/modular.md
--- /srv/.activity-shadow/user/pages/02.about-us/20.SCOUTING/modular.md	2026-06-26 17:56:50.728232819 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/20.SCOUTING/modular.md	2026-07-26 21:46:27.084410202 +0000
@@ -8,7 +8,6 @@
 underconstruction: false
 published: false
 metadata:
-  description: 'Scouting at FRC Team 449, the Blair Robot Project — how we gather and analyze match data to drive strategy at FIRST Robotics Competitions.'
-
+    description: 'Scouting at FRC Team 449, the Blair Robot Project — how we gather and analyze match data to drive strategy at FIRST Robotics Competitions.'
 ---
 
```


### 2026-07-25

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-07-24 00:56:52.476913312 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-07-24 16:02:55.543364247 +0000
@@ -21,7 +21,7 @@
         end_date: '28-08-2026 12:00'
     -
         title: 'Summer classes signup (7/23-7/31)'
-        message: 'Register for our summer programs now! FLL by Aug. 1 or summer math and programming classes by July 31'
+        message: 'Register for our FLL team and summer classes today!'
         start_date: ''
         end_date: '2026-07-31 12:00'
         level: blue
```


### 2026-07-24

```diff

user/pages
diff -ru /srv/.activity-shadow/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md /srv/robot-grav-site/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md
--- /srv/.activity-shadow/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md	2026-07-23 16:44:53.783179917 +0000
+++ /srv/robot-grav-site/user/pages/02.about-us/18.LEADERSHIP/09._past-presidents/text.md	2026-07-23 22:56:24.935348541 +0000
@@ -10,25 +10,25 @@
 ---
 
 ## Past Presidents
-* **2007-2008** Katherine Bertaut
-* **2008-2009** Ben Shaya
-* **2009-2010** Ben Shaya
-* **2010-2011** [Aaron Tucker](https://www.thebluealliance.com/event/2011nc#awards)
+* **2007-2008** Katherine B
+* **2008-2009** Ben S
+* **2009-2010** Ben S
+* **2010-2011** [Aaron T](https://www.thebluealliance.com/event/2011nc#awards)
 * **2011-2012** Eric H
-* **2012-2013** Sagarika Das
-* **2013-2014** Alex Epstein
-* **2014-2015** Harrison Zheng
-* **2015-2016** Karina Chang
-* **2016-2017** Urjita Das
-* **2017-2018** Laura Espinoza
-* **2018-2019** Rye Gleason
-* **2019-2020** Nate Klein
-* **2020-2021** Peter Nesin
-* **2021-2022** Jade Lilian
-* **2022-2023** [Sean Li](https://www.instagram.com/p/CiOvoZmuRHf/?img_index=1)
-* **2023-2024** [Akiva Rosenzweig](https://www.instagram.com/p/Cw-4_b9uyyj/?img_index=1)
-* **2024-2025** [Matthew Nam](https://www.instagram.com/p/C_siSTJR_6b/?img_index=1)
-* **2025-2026** [Oliver Wang](https://www.instagram.com/p/DNVMRKjOjiM/?img_index=1)
+* **2012-2013** Sagarika D
+* **2013-2014** Alex E
+* **2014-2015** Harrison Z
+* **2015-2016** Karina C
+* **2016-2017** Urjita D
+* **2017-2018** Laura E
+* **2018-2019** Rye G
+* **2019-2020** Nate K
+* **2020-2021** Peter N
+* **2021-2022** Jade L
+* **2022-2023** [Sean L](https://www.instagram.com/p/CiOvoZmuRHf/?img_index=1)
+* **2023-2024** [Akiva R](https://www.instagram.com/p/Cw-4_b9uyyj/?img_index=1)
+* **2024-2025** [Matthew N](https://www.instagram.com/p/C_siSTJR_6b/?img_index=1)
+* **2025-2026** [Oliver W](https://www.instagram.com/p/DNVMRKjOjiM/?img_index=1)
 * **2026-2027** [Roman S](https://www.instagram.com/p/DZEParXloUt/?img_index=1) (current)
 
 *Other notable members can be found [here](https://docs.google.com/document/d/1yVYtR1NqEdWcrjKYWmex5kS7q9y_iVc72FNdw-WKk9k/edit?tab=t.0).*
Only in /srv/robot-grav-site/user/pages/03.community/02._community-events: betterdemo.jpg
Only in /srv/robot-grav-site/user/pages/03.community/02._community-events: dumbo.jpg
Only in /srv/robot-grav-site/user/pages/03.community/02._community-events: stemfair.jpg
diff -ru /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md
--- /srv/.activity-shadow/user/pages/03.community/02._community-events/text.md	2026-07-19 13:05:19.426181720 +0000
+++ /srv/robot-grav-site/user/pages/03.community/02._community-events/text.md	2026-07-23 21:19:34.629289281 +0000
@@ -1,7 +1,7 @@
 ---
 title: 'Community: Text: Events, Advocacy'
 image_align: right
-media_order: 'makerFaire.png, mkpcSciExpo2018-original.jpg'
+media_order: 'makerFaire.png, mkpcSciExpo2018-original.jpg, stemfair.jpg, betterdemo.jpg, dumbo.jpg'
 menu: 'Text: Community Events'
 alt: 'Team members engaging with young visitors at a community STEM outreach event'
 ---
@@ -9,21 +9,30 @@
 Our team members come from many backgrounds and cultures. We are dedicated to giving back our diverse community and the world at large, inspiring and preparing students for careers in STEM through outreach events, workshops, and long-term parnerships.
 
 ## Appearances
-We give talks and robot demos at such community events as:  
-* Takoma Park Middle School STEAM Night
-* Robert Frost Middle School STEM Night
-* USA Science & Engineering Festival
+We give talks and robot demos at such community events as: 
+* Takoma Park Folk Festival
 * Rockville Science Day
-* Montgomery Knolls/Pine Crest Elementary School STEM Fair
-* The Montgomery County Public Schools STEM Showcase
-* KID Museum Robotics Day
-* KIDFest
-* Maryland Robotics Alliance Education Day
-* Every Girl Can STEAM Conference
-* Savvy STEM Girl Mini Camp
-* Females in Science and Technology Conference  
-
-## Advocacy
-We advocate for robotics legislature and STEM education with:  
-* [MocoRobo](https://www.instagram.com/moco_robotics/)
-* [National Advocacy Conference](https://mysasa.org/national-advocacy-conference/)
\ No newline at end of file
+* KID Museum Invent the Future Expo
+* GBTLA Learning Academy
+* FDA Family Day
+
+## STEM Fairs
+We visit underserved schools throughout our community to provide students with unique, hands-on STEM experiences and education. Here are some of the schools we've visited: 
+* Rolling Terrace ES
+* Bethesda ES
+* Charles Drew ES
+
+## STEM Nights
+STEM Nights are our schoolwide, one-night demos where we let kids drive our outreach robot, Dumbo, which was made specifically for these events! This year, we've visited these schools: 
+* Silver Creek MS
+* Tilden MS
+* Burnt Mills ES
+* East Silver Spring ES
+* Viers Mill ES
+* Montgomery Blair HS
+
+## FLL Tournament
+This year, our second year hosting our FLL Tournament (The Blazers Beltway Blast), we saw 25 teams attending and had over 60 volunteers participate, which is almost double the amount of volunteers since last year! 
+
+## Volunteering
+We love helping out at FIRST events! This past year, 10 team members volunteered at the Battle of Baltimore, totalling 119 hours. 
\ No newline at end of file
diff -ru /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md
--- /srv/.activity-shadow/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-07-17 19:46:01.802023688 +0000
+++ /srv/robot-grav-site/user/pages/03.community/04.fll-team/02._java-programming-class-body/text.md	2026-07-23 23:03:53.597078651 +0000
@@ -11,7 +11,9 @@
 
 All students in grades 5-8 are invited to apply. The season starts in September and runs into the new year. (Just how far into the year depends on the team's performance in early-2027 tournaments.)
 
-**Find more details and the application [here](https://forms.gle/c1Hs4XFMk3XrNnyG7). Applications are open until July 20!** 
+**Find our flyer [here](/media/flyers/fll-flyer-2026/flyer.pdf).**
+
+**Find more details and the application [here](https://forms.gle/c1Hs4XFMk3XrNnyG7). Applications are open until August 1st!** 
 
 **About FLL:** [FIRST LEGO League](https://www.firstlegoleague.org) is a robotics competition for middle schoolers. Under the guidance of 449 team members, students learn to build and program a robot ([EV3 Mindstorms](https://education.lego.com/en-us/product-resources/mindstorms-ev3/downloads/building-instructions/)) to solve real-world problems. Through this experience, they develop leadership, collaboration, and technical skills!
 
diff -ru /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md
--- /srv/.activity-shadow/user/pages/03.community/07.summer-classes/default.md	2026-07-23 17:09:58.785748165 +0000
+++ /srv/robot-grav-site/user/pages/03.community/07.summer-classes/default.md	2026-07-24 00:54:24.575159160 +0000
@@ -18,16 +18,16 @@
 
 ### Sign up for summer classes! 
 
-449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1st & 2nd to August 22nd & 23rd**. These classes are available for **all students K-12**, and will be taught by our team’s members, with dedicated curriculums for each class. More information on each class can be found in the links below. **Signups are due July 31st**.
+Team 449 is dedicated to giving back to our community through education. This summer, we’ll be teaching 4 **free and virtual** classes, running from **August 1 to 23**. Hosted on Google Meet, these classes are available for **all students in grades K-12**, and will be taught by our team’s members, with a dedicated curriculum for each class. More information on each class can be found at the links below. **Signups are due July 31**.
 
-[_Algebra 1 Bootcamp:_](https://docs.google.com/forms/d/e/1FAIpQLScYXokYeYmHDFhwBQyKfj44WqlBLTYRyFjrRuAmBQncw33vKg/viewform) An introduction to Algebra 1 math
-August 1st - 22nd, 11:00 AM - 12:00 PM, Saturdays
+[_Algebra 1 Bootcamp:_](https://docs.google.com/forms/d/e/1FAIpQLScYXokYeYmHDFhwBQyKfj44WqlBLTYRyFjrRuAmBQncw33vKg/viewform) Math: Introduction to Algebra 1 (generally recommended for students in grades 4-8)
+<br>August 1-22, Saturdays 11 a.m.-noon 
 
-[_Python PROgramming:_](https://docs.google.com/forms/d/e/1FAIpQLSeuM5_z1_L32aykdMXssF83LMSMWI2RZ_rc256pWCCeD8RfDw/viewform) Python, general programming, for complete beginners
-August 1st - 22nd, 2:00 PM - 3:00 PM, Saturdays
-
-[_Scratch Simplified:_](https://docs.google.com/forms/d/e/1FAIpQLSfXfMJhcCq6bfMVrPZh2OwJE5TbCmXtrx8e0-lxEV0FlkV0qA/viewform) Scratch, block-based visual programming, for complete beginners
-August 2nd - 23rd, 11:00 AM - 12:00 PM, Sundays
+[_Python PROgramming:_](https://docs.google.com/forms/d/e/1FAIpQLSeuM5_z1_L32aykdMXssF83LMSMWI2RZ_rc256pWCCeD8RfDw/viewform) Python: general programming for complete beginners
+<br>August 1-22, Saturdays 2-3 p.m.
 
 [_CAD Basics:_](https://docs.google.com/forms/d/e/1FAIpQLSd-AFnm7gSYDcH8MFdhobilZ9QoSqVfI3Otv11_56Upcj2slg/viewform) Computer-Aided Design (CAD) Onshape for beginners
-August 2nd - 23rd, 2:00 PM - 3:00 PM, Sundays
+<br>August 2-23, Sundays 11 a.m.-noon
+
+[_Scratch Simplified:_](https://docs.google.com/forms/d/e/1FAIpQLSfXfMJhcCq6bfMVrPZh2OwJE5TbCmXtrx8e0-lxEV0FlkV0qA/viewform) Scratch: block-based visual programming for complete beginners
+<br>August 2-23, Sundays 2-3 p.m.
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/03.community: _registration
diff -ru /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md
--- /srv/.activity-shadow/user/pages/05.resources/02._text-top/text.md	2026-07-10 23:14:15.615286845 +0000
+++ /srv/robot-grav-site/user/pages/05.resources/02._text-top/text.md	2026-07-23 22:54:26.238731005 +0000
@@ -8,3 +8,5 @@
 Explore Team 449's public [GitHub repositories](https://github.com/blair-robot-project) for our robot code and tools.
 
 Read our [2026 Flywheel Calculations Whitepaper](/media/whitepapers/2026/flywheel-calculations-latest.pdf).
+
+Read the [whitepaper written by our Data Science team](https://www.chiefdelphi.com/t/introducing-prior-ridge-regularization-for-frc-rating/519531) on pRidge.
\ No newline at end of file
Only in /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google: DoDSTEM logo-Revised with space.png
Only in /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google: full_color_dowstem_logo.png
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google/text.md	2026-07-23 17:15:39.719014234 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/01.CURRENT-SPONSORS/05._google/text.md	2026-07-24 01:03:07.135489997 +0000
@@ -1,11 +1,11 @@
 ---
 url: 'https://dodstem.us/'
-title: _dodstem
-media_order: 'DoDSTEM logo-Revised with space.png'
+title: _dowstem
+media_order: full_color_dowstem_logo.png
 image_align: right
 image_height: 120
 alt: 'DoD STEM logo'
 ---
 
-### [DoD STEM](https://dodstem.us/)
+### [DoW STEM](https://dowstem.us/)
 Diamond Sponsor
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels: style.css
diff -ru /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md
--- /srv/.activity-shadow/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md	2026-07-17 20:17:11.255709009 +0000
+++ /srv/robot-grav-site/user/pages/05.sponsor-information/02.SPONSOR-BENEFITS/08._sponsorship-levels/text.md	2026-07-23 23:57:22.430419888 +0000
@@ -11,18 +11,6 @@
 **Your name and logo will travel** with one of the region's most visible robotics programs. We can display it on our robot and team apparel at multi-day district competitions, on our Bunnybots livestream, and across the schools and community events we reach throughout the year. 
 
 <a id="levels"></a><a id="bronze"></a><a id="silver"></a><a id="gold"></a><a id="diamond"></a>
-<style>
-.tiers{display:flex;flex-direction:column;gap:12px;margin:1.25rem 0}
-.tier{background:#fff;border:1px solid #e6e6e6;border-left-width:4px;border-radius:10px;padding:.95rem 1.2rem}
-.tier-head{display:flex;align-items:baseline;justify-content:space-between;gap:12px}
-.tier-name{font-size:18px;font-weight:700}
-.tier-price{font-size:22px;font-weight:700;white-space:nowrap}
-.tier-sub{font-size:13px;color:#6b6b6b;margin-top:3px}
-.tier-benes{list-style:none;margin:10px 0 0;padding:0}
-.tier-benes li{display:flex;align-items:flex-start;gap:9px;font-size:15px;line-height:1.5;margin:6px 0}
-.tier-benes .fa{margin-top:3px}
-.tier-flag{display:inline-block;font-size:11px;font-weight:700;color:#fff;background:#a7000a;padding:1px 9px;border-radius:999px;margin-left:9px;letter-spacing:.03em;vertical-align:middle}
-</style>
 
 <div class="tiers">
   <div class="tier" style="border-left-color:#b0773e">
@@ -61,7 +49,7 @@
     <div class="tier-head"><span class="tier-name" style="color:#a7000a">Title Sponsor<span class="tier-flag">Flagship</span></span><span class="tier-price">$6,000</span></div>
     <div class="tier-sub">includes Diamond, plus:</div>
     <ul class="tier-benes">
-      <li><i class="fa fa-check" style="color:#a7000a" aria-hidden="true"></i>Title sponsorship of <a href="/bunnybots">Blair Bunnybots</a> or our _FIRST_ LEGO League tournament tournament</li>
+      <li><i class="fa fa-check" style="color:#a7000a" aria-hidden="true"></i>Title sponsorship of <a href="/bunnybots">Blair Bunnybots</a> or our <i>FIRST</i> LEGO League tournament</li>
       <li><i class="fa fa-check" style="color:#a7000a" aria-hidden="true"></i>Limited to one per event</li>
     </ul>
   </div>
diff -ru /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md
--- /srv/.activity-shadow/user/pages/09.announcements-data/announcements-data.md	2026-07-23 15:50:47.176912631 +0000
+++ /srv/robot-grav-site/user/pages/09.announcements-data/announcements-data.md	2026-07-24 00:56:52.476913312 +0000
@@ -11,6 +11,7 @@
         start_date: '08-07-2026 12:00'
         end_date: '02-08-2026 00:01'
         level: blue
+        published: 0
     -
         title: 'watch the Worlds 2026 video (displays 8/2-8/28)'
         level: blue
@@ -20,10 +21,11 @@
         end_date: '28-08-2026 12:00'
     -
         title: 'Summer classes signup (7/23-7/31)'
-        message: 'Registration for summer classes is now open until July 31st! '
+        message: 'Register for our summer programs now! FLL by Aug. 1 or summer math and programming classes by July 31'
         start_date: ''
         end_date: '2026-07-31 12:00'
-        level: yellow
+        level: blue
+        link: /community
 visible: false
 ---
 
diff -ru /srv/.activity-shadow/user/pages/11.error/error.md /srv/robot-grav-site/user/pages/11.error/error.md
--- /srv/.activity-shadow/user/pages/11.error/error.md	2026-07-10 14:25:40.692123929 +0000
+++ /srv/robot-grav-site/user/pages/11.error/error.md	2026-07-23 23:00:04.647988101 +0000
@@ -10,4 +10,4 @@
 #This page is
 ![screenshot-2026-06-09-at-2-43-33-pm](screenshot-2026-06-09-at-2-43-33-pm.png "screenshot-2026-06-09-at-2-43-33-pm")
 
-We're sorry about that! (Shout-out to our friends at [Team 404](https://www.argsrobotics.org/) in Petersburg, Va.)
\ No newline at end of file
+We're sorry about that! (Shout-out to our friends at [Team 404](https://www.argsrobotics.org/) in Petersburg, VA!)
\ No newline at end of file
Only in /srv/robot-grav-site/user/pages/12.media: flyers

user/themes/mod-quark
Only in /srv/robot-grav-site/user/themes/mod-quark/css: sponsorship-levels.css
diff -ru /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig
--- /srv/.activity-shadow/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-23 17:24:18.419854271 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/templates/modular/text.html.twig	2026-07-23 23:51:12.179984913 +0000
@@ -18,6 +18,8 @@
     {% set post_html = content_parts[0] %}
 {% endif %}
 
+<link rel="stylesheet" href="{{ url('theme://css/sponsorship-levels.css') }}">
+
 <section class="section modular-text {{ page.header.class}} bg-gray">
     <section class="container {{ grid_size }}" style="text-align: {{ page.header.text_align|default('left') }}">
         {% if page.header.year_bar %}
Only in /srv/robot-grav-site/user/themes/mod-quark/templates/modular: text.html.twig.bak-20260723-234656
```


### 2026-07-23

```diff

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-07-23 19:08:10.350362438 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-07-23 19:08:20.614767436 +0000
@@ -498,4 +498,3 @@
 .year-index p a:hover {
     text-decoration: underline;
 }
-/* activity-log.sh top-insert test 2026-07-23b, safe to remove */
```


### 2026-07-23

```diff

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-07-23 18:24:22.888609195 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-07-23 19:08:10.350362438 +0000
@@ -498,3 +498,4 @@
 .year-index p a:hover {
     text-decoration: underline;
 }
+/* activity-log.sh top-insert test 2026-07-23b, safe to remove */
```


### 2026-07-23

```diff

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-07-23 18:24:10.416122764 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-07-23 18:24:22.888609195 +0000
@@ -498,4 +498,3 @@
 .year-index p a:hover {
     text-decoration: underline;
 }
-/* activity-log.sh test edit 2026-07-23, safe to remove */
```

### 2026-07-23

```diff

user/themes/mod-quark
diff -ru /srv/.activity-shadow/user/themes/mod-quark/css/custom.css /srv/robot-grav-site/user/themes/mod-quark/css/custom.css
--- /srv/.activity-shadow/user/themes/mod-quark/css/custom.css	2026-07-22 21:17:47.230813479 +0000
+++ /srv/robot-grav-site/user/themes/mod-quark/css/custom.css	2026-07-23 18:24:10.416122764 +0000
@@ -498,3 +498,4 @@
 .year-index p a:hover {
     text-decoration: underline;
 }
+/* activity-log.sh test edit 2026-07-23, safe to remove */
```
