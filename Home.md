# Welcome to ModernMT

ModernMT is a **context-aware**, **incremental** and **distributed** general purpose Machine Translation technology.

MMT will overcome four technology barriers that still hinder the wide adoption of currently available MT software by end-users and language service providers:

* MMT will be a ready to install application that will not require any initial training phase.
* The MMT system will manage context automatically so that it will not require building domain-specific systems.
* MMT will enable scalability of data and users so that no more expensive ad-hoc hardware installations are needed.
* MMT will create a data collection infrastructure that accelerates the process of filling the data gap between large web companies and the machine translation industry.

## Getting Started
If you want to quickly install and run MMT, follow the steps in our [Readme](https://github.com/ModernMT/MMT#your-first-translation-with-mmt).

Once tested the system with an example engine, we suggest to read our [API Documentation](https://github.com/ModernMT/MMT/wiki/API-Documentation), you will find all the details about ModernMT REST API, fundamental if you want to start using MMT in your own translation process.

# Translation process in ModernMT
Translation process in MMT is quite different from common, non-adapting Machine Translation technologies. The models you can create with this tool do not merge all the parallel data into a single indistinguishable heap; separate containers for each data source are created instead. We call them **domains**.

## Domain
A **domain** is a container of thematic parallel text; good examples of domains could be *Europarl*, a customer Translation Memory or even the content of a multilingual website. In short, there is no strict definition of what a **domain** must contains; it's up to the user that can *create* a domain, *append* a single contribution (source/translation pair) or *import* in batch all translation units coming from a TMX for example.

## Context Vector
MMT is able to adapt the output of the same exact source text, changing the translation accordingly to a given **Context Vector**. This data structure holds a score for each one of the most relevant domains for a translation and this information is used during decoder to change the internal models probabilities.

Calculating a Context Vector is indeed very simple, and it's done automatically by ModernMT when invoking the [Translate API](https://github.com/ModernMT/MMT/wiki/API-Documentation/#translate-text).
You can specify a text, called `context`, that could better qualify the source sentence you want to translate: if, for example, you're about to translate a sentence from a document, you can use a bunch of lines that come right before the source sentence itself.

It is also possible to explicitly calculate the Context Vector with the [Context Guessing API](https://github.com/ModernMT/MMT/wiki/API-Documentation#context-guessing). This comes handy when you want to analyze a large content, such as an entire document, and reuse the calculated Context Vector for multiple translation requests directly passing it to the [Translate API](https://github.com/ModernMT/MMT/wiki/API-Documentation/#translate-text).
