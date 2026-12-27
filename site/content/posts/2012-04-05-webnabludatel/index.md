---
title: 'Webnabludatel: how we built an app for election observers'
description: 'How a team of volunteers built a mobile app for observers at the Russian presidential election on 4 March 2012.'
pubDate: 2012-04-05
slug: 2012-04-05-webnabludatel
tags: ['startup', 'social projects', 'ruby on rails', 'open source']
projects: ['webnabludatel']
translatedPosts:
  ru: '2012-04-05-webnabludatel-rus'
---

_This post first appeared in Russian [on Habr](https://habr.com/ru/articles/141515/) on 5 April 2012. This is its translation, with the later updates gathered at the end._

4 March 2012 was a crazy day for all of us: not only as citizens of Russia, but also as the people behind Webnabludatel, which means "web observer". Now that we have recovered a little from those days, I want to tell you how we built the service, what we learned and whether we plan to stop here.

## How it started

It all started with the protests that followed the results of the parliamentary election. In a couple of hours, I, Alexey Poimtsev, and a few friends — Nastya Demina, Arsen Kazibekov and Olya Suvorova — made a page called helpwall.info, spread it through social networks and gathered volunteers ready to help protesters in trouble. Luckily, nobody needed our help: the protests were peaceful.

We did not want to stop there, and just in time I came across [a post by Ilya Segalovich](https://habr.com/ru/articles/135108/). Among his ideas was an electronic diary for election observers. I posted the idea on Facebook, and friends answered quickly.

The first to join were Arsen Kazibekov, Timofey Tsvetkov, Dima Valetin and Ilya Obshadko, then Sergey Nebolsin, Nastya Demina, Tanya Misyutina, Lyosha Efimov, Sergey Eroshenkov, Kostya Baev, Kolya Seskin, Anton Bondarev and Lyosha Trofimenko. Andrey Buzin and Grisha Melkonyants of Golos, the election monitoring movement, helped us more than I can say.

## What we built

At first we worked in two directions, video monitoring and a mobile app for observers, but we soon saw that splitting our effort made no sense and focused on the app. The plan was:

- collecting data about violations;
- filing complaints and passing the data to lawyers;
- following the court cases against the violators.

!["Me" in the app: sign-in with Facebook, Twitter or a name and email, the observer's status and a photo of their credentials](./profile.webp)

With little time and few people, we limited ourselves to the first item and left the others for whatever time remained. We agreed to make the source code open to anyone, and put it [on GitHub](https://github.com/webnabludatel).

Meanwhile we watched what other groups were building. The developers of one of them, which I will not name, even suggested that we drop our mobile app and adapt our server to theirs. We were sure of ourselves and refused, rightly so: unlike ours, their app never worked properly. Another group turned down our invitation early on, but joined us later, when they ran into trouble with their server, and helped a lot with the final testing of the Android app.

![The checklist of suspicious activities in the app: switches for violations, photos and videos of violations](./checklist.webp)

## Election day

As the election came closer, we worked on the project around the clock. We knew we might not finish everything, so we focused on the main thing: collect as much information as possible and visualize it later. In the last days we slept a few hours a night, and one of us came down with a fever right before 4 March, yet pulled himself together and came back.

On election day Arsen Kazibekov, Nastya Demina, Kostya Baev and Ilya Segalovich worked as observers at polling stations, while Timofey Tsvetkov, Sergey Nebolsin, Lyosha Efimov, Anton Bondarev, Lyosha Trofimenko, Kolya Seskin and I kept the app running on the server and wrote the missing pieces of code on the fly. We went home at 4 a.m., dead tired.

## What came of it

- Observers had a checklist of violations.
- They had reference materials at hand.
- We collected statistics of violations.
- We collected photos of the final protocols of polling stations and passed them to every organization interested: Golos, Slon, Gracon and others.

Not everything was perfect, but you cannot expect perfection from a new kind of app, built in a short time by a small team of experts.

We are now talking with colleagues from Ukraine and Moldova, who will soon need to organize election observation too.

## Who built it

- **Coordination:** Alexey Poimtsev (Progress Engine) and Ilya Segalovich (Yandex).
- **Server:** Timofey Tsvetkov (Evil Martians), Sergey Nebolsin (Prophotos), Alexey Trofimenko (Eviterra), Nikolay Seskin (Evrone).
- **Frontend:** Konstantin Baev, Sergey Eroshenkov.
- **Design and interface:** Tatyana Misyutina (Evil Martians), Anton Bondarev (Evrone).
- **Mobile apps:** Ilya Obshadko (XMP soft), Dmitry Valetin (R Style), Alexey Efimov (Yandex).
- **PR:** Anastasia Demina (Digital October), Arsen Kazibekov (Smart Wall and Krona Mobile).

Special thanks to everyone who tested the app, Evgeny Danilov and other experts among them.

## Tools

- Server: Ubuntu 10.04 on AWS.
- Database: PostgreSQL.
- Application server: Ruby on Rails 3.2.1, Unicorn and Nginx.
- Development environments: RubyMine, Xcode, Eclipse.
- Operating systems: mostly OS X Lion on 15-inch MacBook Pros.
- Monitoring: Scout, New Relic and Airbrake.
- Teamwork: Basecamp; tasks for developers: Pivotal Tracker, GitHub Issues, Basecamp, Skype, email, phone and talking in person.
- Source code: GitHub.
- Cups of coffee: counting them raised an exception. We could not fully make sense of it, but it said something about too many.

## Updates after publication

- To save money, we turned off the server that ran the app. The statistics and the photos of the final protocols stayed available, the personal reports did not. We kept a dump of the database and the file system, so all the data could be provided on request.
- With so many Android phone models, we could not test the app on every device. Some of them sent incorrect data: Timofey Tsvetkov, for example, noticed messages dated far in the future and wrote a rake task to fix them.
- Webnabludatel was nominated for the best use of technology for social good at the Deutsche Welle Blog Awards.

## In the press

- [Novaya Gazeta](http://www.novayagazeta.ru/news/54190.html) (in Russian)
- [RIA Novosti](http://www.ria.ru/vybor2012_hod_vyborov/20120214/565765738.html) (in Russian)
- [Digit](http://www.digit.ru/technology/20120214/389252760.html) (in Russian)
- [Financial Times](http://blogs.ft.com/beyond-brics/2012/03/02/russia-apping-the-elections/)
- [An interview with Alexey Poimtsev and Ilya Segalovich on TV Rain](https://www.youtube.com/watch?v=I9jQmU4kEeQ) (in Russian)
- [The presentation at Mobifest 2012](http://www.slideshare.net/alexeypoimtsev/mobi-fest-2012-presentation)

Many of these links may no longer work.
