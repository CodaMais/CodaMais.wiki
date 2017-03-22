## Revision History 

| Date       | Version | Description                                                               | Author(s)                               |
|------------|--------|--------------------------------------------------------------------------|-----------------------------------------|
| 17/03/2017 | 1.0    | Document Opening.                                                   | Thiago Freire                           |
| 18/03/2017 | 1.1    | Introduction.                                                              | Thiago Freire, Roger Lenke e João Paulo |
| 18/03/2017 | 1.2    | Product Overview.                                                  | Roger Lenke e João Paulo                |
| 18/03/2017 | 1.3    | User Positioning and View.                                       | Thiago Freire                           |
| 18/03/2017 | 1.4    | Main User Needs and Environment.                           | Ronyell                                 |
| 18/03/2017 | 1.5    | Competition Alternatives.                                               | João Paulo e Igor Gabriel               |
| 18/03/2017 | 1.6    | Review, Complements and Scope.                                           | Allan Jefrey                            |
| 18/03/2017 | 1.7    | Resources.                                                                | Kairon Velozo                           |
| 18/03/2017 | 1.8    | Involved.                                                              | João Paulo                              |
| 19/03/2017 | 1.9    | Business Opportunity, Product Position Judgment and Complements. | Allan Jefrey                            |
| 20/03/2017 | 2.0    | Non-Functional Requirements. | Kairon Velozo                            |

## Summary

[1. Introduction](#1-introduction)  
&nbsp;&nbsp;[1.1. Objectives](#11-objectives)  
&nbsp;&nbsp;[1.2. Scope](#12-scope)  
&nbsp;&nbsp;[1.3. Document Overview](#13-document-overview)  
[2. Positioning](#2-positioning)  
&nbsp;&nbsp;[2.1. Business Opportunity](#21-opportunity-of-business)  
&nbsp;&nbsp;[2.2. Problem Description](#22-problem-description)  
&nbsp;&nbsp;[2.3. Product Position Statement](#23-sentence-of-product-position)  
[3. User Description](#3-User-Description)  
&nbsp;&nbsp;[3.1. User](#31-user)  
&nbsp;&nbsp;[3.2. Main User Needs](#32-main-user-needs)  
&nbsp;&nbsp;[3.3. User Environment](#33-user-environment)  
&nbsp;&nbsp;[3.4. Alternatives and Competition](#34-alternatives-and-competition)  
[4. Involved](#4-involved)  
[5. Product Overview](#5-overview-of-the-product)  
&nbsp;&nbsp;[5.1. Product Perspective](#51-product-perspective)  
&nbsp;&nbsp;[5.2. Product Features](#52-product-features)  
&nbsp;&nbsp;[5.3. Non-Functional Requirements](#53-requirements-non-functional)  
[6. References](#6-references)  

## 1. Introduction

### 1.1. Objectives

The purpose of this document is to assist the development team by providing a more aligned view of the product scope for developers. It is also the purpose of this document to validate the central idea of the system with the client, as well as to promote the understanding of the reader, be it user or investor, about the central idea of the platform.

### 1.2. Scope

In recent years, the technological growth has strengthened the distribution of information around the world. In this way, it becomes increasingly easier to acquire knowledge on the most diverse subjects. In this context, CodaMais was conceived with the objective of facilitating even more knowledge acquisition by offering a safe and interactive source of information regarding programming in C language. In addition, the system has gamification techniques implemented to make learning more interesting, encouraging the student to continue practicing.

### 1.3. Document Overview

This document contains details about the characteristics of the system to be build, clarifying the problems that stimulated its creation and the solutions proposed to them.

The organization is as follows: initially the reasons that influenced the development of the application, as well as the description of those involved, are clarified. Subsequently, the features of the product and its functionalities are presented.

## 2. Positioning

### 2.1. Business Opportunity

The traditional study model, where the teacher exposes the content and the student only receives the information - in most cases passively - is increasingly inadequate to the current reality. Several people study independently, seeking knowledge about various subjects that may interest them.

Thus, CodaMais can be inserted in the context of the information market, in order to present safe content, theory and practice in one place, an independent and efficient way of learning, as well as means to keep the student interested in knowledge and constantly practicing programming in C language to solve logical problems that can help you in real day-to-day problems.

### 2.2. Problem Description

| The problem would be       | the difficulty in learning and exercising the use of C language in traditional forms,                                                                                                              |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| that affects               | people who want to learn to program in this language,                                                                                                                                      |
| whose impact is          | the low performance in language learning, both independently and academically                                                                                                     |
| and a good solution would be | an interactive software that will help students learn C language in an intuitive and simple way using gamification techniques to achieve this goal efficiently. |

### 2.3. Product Position Statement

| For          | independent students                                                                                                                                                                                                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| who           | wish to learn to program or practice programming logics using C Language,                                                                                                                                                                                                                                                                               |
| the CodaMais    | is a Web aplication,                                                                                                                                                                                                                                                                                                                                                      |
| that           | presents safe content and exercises with code correction submitted referring to Language C,                                                                                                                                                                                                                                                                         |
| different from | other websites and tools (Uri Online Judge, Codecademy, Hackerrank) that offer mostly only practice or only content in various languages,,                                                                                                                                                                                                             |
| our product | Is focused on the free and efficient learning of Language C, linking theory - source of safe information - and practice - fixing  and detached exercises to maintain the constant practice - in a single platform, where the student is stimulated by techniques of gamification to solve logical problems that strengthen the notion of algorithms and pattern perception. |

## 3. User Description

### 3.1. User

| Name          | Description                                                                         | Responsibility                                                                                                                                                                                       |
|---------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Administrator | Person who manages the language C learning platform                  | Add new exercises for students, add content to make learning more complete and efficient, check malicious students in doubting forums, and drive them away. |
| Student     | Person who will use the platform to get more knowledge in the C language | View learning content, respond to exercises, take questions.                                                                                                                              |

### 3.2. Main User Needs

| Need                                                           | Concern                                                   | Propose Solution                                                                                                                                              | Actual Solution                                                                                                                   |
|-----------------------------------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Learn how to program in C interactively                         | Root the knowledge gained on programming               | Join of theoretical and practical contents in the same environment                                                                                                     | Platforms only with theory or only with practice and without focus on one language.                                             |
| Exercise logical reasoning to solve programming exercises | Help to understand programming problems              | Obtain help to understand the problem in the exercise itself or in a forum on the platform itself                                                     | Get help through third party forums/sites.                                                                         |
| Practice constantly programming in Language C              | Offer means to motivate consistent practice in a fair way | Single exercises and other activities on the platform, which worth points for a healthy competition among students, and the only allowed language is C | Competition among users of websites regarding programming problems, which can be solved in more than one language. |

### 3.3. User Environment

The software must be accessed from a device connected to the internet using a browser. The user experience should be similar on any device, but can be compromised by the speed of the internet.

### 3.4. Alternatives and Competition

#### 3.4.1. Codecademy

It is a site that has an interactive platform online and offers free coding classes in programming languages. The service works in a way that allows users to progress through the lessons, getting in touch with more language concepts progressively.

#### 3.4.2. Hackerrank

HackerRank is a technology company that focuses on competitive programming challenges for consumers and businesses. It has a community of more than one million developers. HackerRank programming challenges can be solved in such a variety of programming languages (including Java, C++, PHP, Python, SQL).

#### 3.4.3. Uri Online Judge

It is a platform that aims to solve problems and challenges in different programming languages, with a competitive format. In addition, there is an academic mode where it is possible for teachers to create disciplines and exercise lists for students.

## 4. Involved

| Name                             | Description                            | Major Responsabilities                                              |
|-----------------------------------|--------------------------------------|---------------------------------------------------------------------------|
| Allan Jefrey Pereira Nobre        | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Hugo Alves dos Santos Barbosa     | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Igor Gabriel Marciano Evangelista | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| João Paulo Nunes Soares           | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Kairon Velozo Brito               | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Roger da Silva Lenke              | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Ronyell Henrique dos Santos       | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Thiago Nogueira Freire            | Member of the development team. | Fulfill the project, developing and maintaining the documentation and software. |
| Maurício Serrano            | Project and Product Advisor and Evaluator. | Follow, evaluate and guide the development of the project. |
| (Coach)            | Product Advisor. | Follow and guide the development of the project. |

## 5. Product Overview

### 5.1. Product Perspective

The system aims to provide an interactive and user-friendly way to learn programming logic and C-language structures in a way that makes it less difficult and more interesting to learn.

### 5.2. Product Features

| Manage user profile  | The resource will allow the registration of the user through data such as email and password. The user will also have the possibility to access the restricted area using his personal access data.                                                                                                                  |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Post forum              | It allows the posting of doubts about the content proposed in the platform by the user. The feature provides greater interaction among platform users.                                                                                                                                      |
| View content          | This feature allows the user to view contents of the platform by the user. These resources could be explanatory texts, images to aid understanding of the content and videos related to the theme.                                                                                  |
| View exercises        | Through the resource the users of the platform will be able to see the exercises related to the topic studied.                                                                                                                                                                                          |
| Submit exercises          | The functionality will allow users to submit their solutions to the exercises proposed in the contents. In addition, the user can get feedback on the solution sent.                                                                                                                        |
| Obtain help about the exercises | With this feature you can get tips on solving exercises, if you need to.                                                                                                                                                                                                           |
| Unlock achievements           | This feature is related to the gamification proposal. This feature will allow the user to obtain achievements taking into account their engagement with the platform content. Achievements can also be obtained by the time of participation and interaction with other users. |
| Users Ranking          | This functionality is also involved with the gamification proposal. Users will be ranked taking into account the points obtained during the realization of several activities available on the platform, be they theoretical or practical.

### 5.3. Non-Functional Requirements

| Usability     | The application should offer a modern and simple interface to be used, allowing a good user experience.                                  |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Reliability | The application must use good security practices to ensure the protection of user data and the frustration of possible malicious attacks. |
| Performance      | The application should provide fast and satisfying performance in tasks involving feedback to the user.                                                        |
| Supportability | The application must be compatible with the most used browsers in the market, such as: Chrome, Firefox, Safari and Opera.

## 6. References

### 6.1. URI Online Judge. Disponível em <[www.urionlinejudge.com.br](www.urionlinejudge.com.br)>. Access in: 18/03/2017.
### 6.2. Hackerrank. Disponível em <[https://www.hackerrank.com/aboutus](https://www.hackerrank.com/aboutus)>. Access in: 18/03/2017.
### 6.3. Codecademy. Disponível em <[https://www.codecademy.com/pt/about](https://www.codecademy.com/pt/about)>. Access in: 18/03/2017.
