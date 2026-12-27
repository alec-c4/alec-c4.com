---
title: 'How we decided to build CosmoZoo'
description: 'A platform for pet owners and veterinary clinics: a shared medical record, appointments, reminders and a search for lost pets.'
pubDate: 2017-07-17
slug: 2017-07-17-cosmozoo
tags: ['startup', 'mvp']
projects: ['cosmozoo']
translatedPosts:
  ru: '2017-07-17-cosmozoo-rus'
---

_This post first appeared in Russian on the project's Medium blog and [on Habr](https://habr.com/ru/articles/333500/) on 17 July 2017. This is its translation._

As a responsible pet owner (I have a dog and a guinea pig), I regularly take care of things for them: buying food, visiting vets and a dog trainer, buying toys, going to the club, vaccinations and much more.

At some point I found out that not every vet can treat guinea pigs, which count as exotic animals, and learned that there are vets who specialize in rodents. Going from one clinic to another, I saw that they all live apart. Doctors talk to each other mostly within clinic chains, and what you can pass from a doctor at clinic A to a doctor at clinic B is limited. The most you get is a short discharge summary and a prescription for buying medicine.

Few people are happy with that, so we decided to solve the problem.

## Where the name comes from

The result is the CosmoZoo platform. Many people born in the late 70s and early 80s remember Kir Bulychev, the writer who gave his readers Alice Selezneva. Her father, Professor Igor Seleznev, ran the Moscow space zoo, the Cosmozoo. These kind, slightly naive children's books gave our project its name, and I hope they remind you to be ready for the pleasant discoveries and adventures that wait for us in this world beyond the daily routine.

![The entrance to the Cosmozoo: the sign "Космозоо" above a dragon-head gate and flying cars on the lawn](./cosmozoo-gate.webp)

_A still from the film Guest from the Future (1984)._

## Where we started

First we decided to help vet clinics: to give them tools for talking to their clients and to make an electronic medical record of an animal shared by all clinics.

I will say right away that a shared medical record is a painful subject for clinics. Any medical error stays in the history forever and could be used by competitors against them. Many doctors fear that the data in the records will make clients leave for competitors. Well, challenge accepted: our list of tasks now included explaining that clients choose their doctor and clinic themselves anyway, and reviews from former patients will sway that choice far more than the treatment history.

I brought in a few colleagues from Progress Engine to build it. We set the scope of the first stage, the one we could take to our users and partners. Here is what it includes.

## Front office for pet owners

One of the first tasks was to convert as many leads as possible. At first we built the usual sign-in with an email and password and through social networks: Facebook, VKontakte, Twitter and Google. Then we realized that the phone would be the main channel, and that on a phone it is easier to get a password by text message. We changed course and kept only sign-in with a phone number.

Another thing we paid attention to was family accounts. If you are a proud owner of Apple devices, and an even prouder family person and parent, you have probably noticed family sharing: apps, music and other content one of you buys is available to the whole family. We decided that the whole family is responsible for a pet too: a spouse, a child, a relative or someone else may take it to the vet. So every family member has access to the pet's data, and each family has a head who takes care of the organizational and financial side.

The rest is logical and straightforward: you can add and remove pets, mark them as lost (more on that below), book a clinic and get reminders.

Every animal needs attentive care, especially a pedigree one. For example, I learned that a chihuahua's milk fangs should be replaced by permanent ones by the age of one; if they are not, it is time to see a vet, or the bite will be wrong. So that owners do not miss such things, we built reminders. They also include reminders from vets, so that you do not miss a vaccination, and location-based ones, for example to buy a tick collar during an encephalitis outbreak in your area.

Another problem owners often face, especially during the New Year holidays when fireworks frighten dogs, is losing their pets. I regularly see on Facebook that a friend lost a dog on a walk, and honestly, I do not even dare imagine what would happen if ours ran away. There are communities and sites where people post about lost and found animals, and I want to believe that most people and pets find each other again.

We approached this with a bit more technology: we match lost and found reports by several criteria, such as the kind of animal, the date, the place and roughly matching colour. Each criterion has its weight, and reports with a greater weight come first. We even started thinking about computer vision and neural networks for more precise search in the future, but it is too early to talk about that.

## Back office for vets and clinic staff

This part is rather prosaic. Every clinic has doctors and administrators who handle organizational matters. There is a dashboard of appointments and the medical records I described above. But a few details are worth mentioning.

First, to spare vets the fear that someone will cold-call their clients, a clinic sees only the profiles of people who came to it and gave their mobile number. Anyone who wants to lure a competitor's clients with calls or ads would have a hard time getting the numbers.

Second, doctors can log every visit by the visitor's phone number, even if the visitor has no account on the platform yet. When the owner finally signs up, the whole treatment history of their pet is there.

## What comes next

![A girl in a red dress and a goat look at a brontosaurus in a pond in the middle of a park](./cosmozoo-park.webp)

_A still from the film Guest from the Future (1984)._

1. **Mobile apps.** Probably one of the top priorities. It is hard to imagine a high-tech project without a mobile client today, and an app makes the contact with users more personal. On a phone screen it is harder to miss a notification that it is time to scratch your cat behind the ear than in a browser window.
2. **An API for developers.** Here developers can show what they can do and build a whole ecosystem around the platform, solving more and more of owners' problems and offering new services based on what their animals need.
3. **Pet food and supplies.** Another stage is offering the right products for pets, delivered when it suits their owners. We already have several retail partners eagerly waiting for this.
4. **Paying with a saved card.** No comment needed, I think.
5. **Analytics.** Not the nearest future, but the future still. We plan to give research organizations and independent researchers access to analytics, so that this data helps improve pet food, the safety of medicines and, most importantly, the health of your pets.

This and much more is coming in the next releases of the platform. We have plenty of ideas, but we want to hear our users.

The platform is in public testing, and we are signing contracts with vet clinics and other partners. So be merciless to bugs and rough edges, but know that thanks to your comments they will be fixed soon. And I will be happy to hear any criticism.
