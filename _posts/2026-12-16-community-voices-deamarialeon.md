---
#### Blog Post Template ####

#### Post Information ####
title: "Community Voices: Interview with Dea María Léon, scikit-learn core contributor"
date: December 16, 2026

#### Post Category and Tags ####
# Format in titlecase without dashes (Ex. "Open Source" instead of "open-source")
categories:
  - Team
tags:
  - Open Source
  - Machine Learning
  - Community

#### Featured Image ####
featured-image: community-voices/community-voices-deamarialeon/community-voices-deamarialeon.png

#### Author Info ####
# Can accomodate multiple authors
# Add SQUARE Author Image to /assets/images/author_images/ folder
postauthors:
  - name: Cailean Osborne
    website: https://github.com/ccosborne
    email: cailean@probabl.ai
    image: cailean-osborne.png
---
<div>
  <img src="/assets/images/posts_images/{{ page.featured-image }}" alt="">
  {% include postauthor.html %}
</div>

*This post was originally published on the [Probabl blog](https://www.probabl.ai/blog/community-voices-dea-maria-leon/).*

scikit-learn is one of the most widely used tools in data science, counting over 200 million downloads every month. It is often referred to as the Swiss Army knife of machine learning thanks to the versatility of its toolbox, including over 200 estimators and essential workflow tools like train_test_split and StandardScaler.

You may know scikit-learn as the Python library, but behind the code there is a global community that develops, maintains, and sustains it for the benefit of all data scientists all over the world.

Community Voices is our interview series where we introduce you to members of this community: the core maintainers, contributors, educators, community-builders, and many others. Each month, I sit down with a different person to hear how they got involved in scikit-learn, what they’re working on, what they're excited about, and how newcomers can get involved.

## Interview with Dea María Léon

This month, I’m delighted to speak with Dea María Léon ([@DeaMariaLeon](https://github.com/DeaMariaLeon)), a scikit-learn core contributor who has been contributing to the scientific Python ecosystem since 2022. It’s lovely to catch up with Dea and learn more about what she's beeen working on.

**Cailean:** Hi Dea! Tell us a bit about yourself and how you first got involved in scikit-learn.

**Dea:** I'm a professional open source developer, currently contracted by NumFOCUS to contribute to scikit-learn. I have been contributing to the scientific Python ecosystem since 2022. I got involved with scikit-learn by joining its sprints.

I first discovered scikit-learn while taking a Data Science specialisation from the University of Michigan on Coursera. Later, I was lucky enough to receive an "Impact Scholarship", sponsored by NumFOCUS, which let me attend a global online PyData conference for free. I learned about the scholarship through the PyData Paris meetups I was attending.

I took part in that global online conference as a moderator, and the following year I helped select the talks. It was also at that conference that I first heard that contributing to open source was an excellent way to learn. None of the online certifications I had taken had ever mentioned open source. Since I came from unrelated industries, I had never heard of it.

GitHub: [@DeaMariaLeon](https://github.com/DeaMariaLeon)
Website: [deamarialeon.com](https://deamarialeon.com)
LinkedIn: [Dea María Léon](https://www.linkedin.com/in/dea-mar%C3%ADa-l%C3%A9on-11a792/)

**Cailean:** You’ve made significant contributions to scikit-learn’s HTML displays of estimators. What do they do, and why do they matter for users?

**Dea:** The HTML estimator displays in scikit-learn show an estimator or pipeline as an interactive diagram in Jupyter, with its parameters and documentation available through tooltips and links. This makes scikit-learn easier for practitioners to use and can speed up their workflow. Instead of printing parameter settings and other model details, they can see them at a glance.

The rich HTML display existed before I started working on it. Before scikit-learn version 1.6, it used to display basic information of the pipeline. An example below shows a ColumnTransformer with that version.

![HTML display of a ColumnTransformer before scikit-learn 1.6](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-1.png)

If someone needed to see the parameters, they could use `ct.get_params()` to get the following information:

![Output of ct.get_params()](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-2.png)

This is the same example but using the latest scikit-learn version (1.10 at the time of writing) with some of the disclosure widgets activated. Note that every block shows its parameter or fitted attribute values. It’s also possible to copy them to the clipboard:

![HTML display of the same ColumnTransformer in scikit-learn 1.10](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-3.png)

The bonus is that many libraries build on scikit-learn's base classes, so they inherit these displays. This means the improvement reaches a very large number of users. The following example is from the documentation of TabICL, the fully open tabular foundation model, that shows how its users can use the HTML displays, too:

![HTML display of a TabICL estimator, inherited from scikit-learn](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-4.png)

**Cailean:** Was there a particular challenge in building the HTML displays that taught you something about how scikit-learn is designed or maintained?

**Dea:** The biggest challenge in scikit-learn is the core developers' workload: their attention has to be split among many topics and contributors. This is because there are many competing priorities in the scikit-learn roadmap. In addition, the repository gets far more issues and pull requests than the few maintainers can handle. With the rise of AI tools in particular, the number of PRs has increased dramatically.

One way to learn what the project's most important topics are is to attend the team's video calls. There is a public online meeting every two weeks, mainly for people who contribute daily, and another at the end of each month that all contributors are welcome to join. In addition, if you attend in-person sprints, you can meet some of the maintainers there. There is also a Discord server that is open to the public. Again, maintainers' time is scarce, so newcomers should be mindful of it and read the contribution guidelines carefully.

The other challenge is that front-end work can be subjective, and there is often more than one solution to a problem, so it takes time to get everybody on board. When I started working on the HTML displays, I thought that the first step was to agree on the design with a drawing. But later I was asked to actually implement the idea, and modify it later. This took a considerable amount of time. For example, after the very first meeting where we discussed this topic, I came up with the following drawing (done with PowerPoint!).

![Dea's first design sketch for the HTML display, made in PowerPoint](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-5.png)

This is how it actually ended up (with some disclosure widgets activated):

![The final HTML display with disclosure widgets activated](/assets/images/posts_images/community-voices/community-voices-deamarialeon/CommunityVoices-Dea-6.png)

I learnt that sharing drawings was very limited. Maintainers need to see the full proof of concept working to be able to interact with the display and see it working in real life.

>*All in all, I’m really happy with the resulting diagrams. They can always improve, but I think they are very useful.*

**Cailean:** If I remember correctly, you changed careers thanks to open source sprints with scikit-learn and pandas. What was your background before, and what was that first sprint like?

**Dea:** I have had two previous careers and have worked in a wide range of industries. I first earned a BSEE (Bachelor of Science in Electrical Engineering) and held several engineering positions. I used to design, install, repair and program assembly lines and electronic test equipment for factories in Mexico and the US. I'm from a US-Mexico border town, but I worked in the US because I was offered a job there while I was still living in Mexico.

Coding was already part of my engineering job. It was a different kind of coding, because the code ran on machines. As long as the machine ran and did what I wanted, that was proof that my code was correct. In that environment, the ultimate tests are performed on the products being manufactured. Working on a factory floor is a particular experience. Production lines are tough: they are noisy, hectic and sometimes dangerous. Moreover, every single minute that a machine is down or idle means money being burned. Then managers pressure you for a very fast recovery or short delivery times. To this day, I believe that "time is money". Literally.

I have always liked coding. I just thought it would be easier to find a job in the electrical and electronics field in the industrial area where I grew up. As it turned out, factories didn't usually hire women for that: the job ads required applicants to be men. Unfortunately, it still happens. I had to break into the field by working as a technician, repairing machines in harsh factory conditions. Thanks to those jobs, I was able to pay for my English lessons. I used to work long hours as a technician, and then I would cross the border to take the classes at night. I had to learn English to find a good job in my own country. Much later, I learned French to find a job in France.

After completing an MBA, I worked successively as a business, marketing and financial analyst, and also as a freelance consultant. I studied an MBA because I wanted to understand the language of upper management, the language of finance. Besides automation and automotive, I have worked in aeronautics, telecoms and risk management. In business, I liked seeing a project as a whole, finances included. My favourite job was at a helicopter assembly facility, where I helped price, build (worked out their bills of materials) and deliver helicopters. The challenges were both technical and financial: a single pricing mistake would have meant selling a helicopter at a loss.

After my analyst jobs, I taught myself software development through numerous online courses, including the data science specialisation on Coursera where, as I mentioned earlier, I discovered scikit-learn. The reason I started taking online courses was that I love learning and understanding how things work. I come from a very humble background where, unfortunately, ignorance was the norm. That's why I deeply appreciate people who share their knowledge. “Education for all” means the world to me.

>*Fast forward to my coding career: my first scikit-learn sprint was challenging, but having direct access to some of the core maintainers was an incredible help.* 

The part of the code I was trying to fix at that first sprint was very simple. The hard part was setting up my development environment, and I didn't know Git or how to use GitHub. I remember being lost on GitHub, and the most useful advice came from Olivier Grisel. He told me in French, "Il faut lire" ("One must read"). I find that so amusing and obvious now.

**Cailean:** In your opinion, what makes sprints such an effective entry point for newcomers? Is there anything you wish you’d known before attending your first one?

**Dea:** Sprints give you access to maintainers, so questions can be answered very quickly. Maintainers also usually prepare a list of beginner-friendly issues to work on during the sprint.

My first sprint was organised by PyLadies and aimed at underrepresented groups, which made the environment friendlier. Guillaume Lemaître was the first person I had contact with at scikit-learn. He helped me through Discord before the sprint to set up my system. That first contact calmed my doubts, and made me feel that people were welcoming.

Right after the scikit-learn in-person sprint, I attended an online pandas sprint where Marco Gorelli helped and replied to newcomers like me. He is another person I’m very grateful to, besides Guillaume. I wish I had practised Git more before attending. I had to tackle many new subjects at once.

**Cailean:** You’ve since contributed to several libraries in the PyData ecosystem. How do these projects connect, and how has working in them shaped you as a developer?

**Dea:** Contributing to different libraries is valuable because each one is different and you learn a lot. You can then bring ideas from one project to another, and you become aware of the tools that are available.

When I worked on pydata/sparse, I already knew how to add some CI tools (like contribution templates) and had practised writing tests. I had learned those skills while contributing to Narwhals as a volunteer. I had also learned Sphinx, the documentation tool, while working on pandas. I was then already familiar with it when I overhauled the sparse documentation. That work was funded by Quansight. All these experiences later helped me in my work on scikit-learn.

> *Meeting the community is very helpful, too. The human side of this work matters, even though for me it has happened mostly online. I strongly encourage anyone who wants to break into this field to attend meetups, sprints and video calls. Volunteering is another great way to get yourself known.*

Once I heard on a podcast “being unknown is your worst enemy.” Walking into a meetup or a room full of strangers is challenging. But with time it gets easier, and those strangers may even become your friends.

**Cailean:** Many people see open source as unpaid work done in their spare time. But that’s not always true. For example, you’ve been paid for open source work, including through grants managed by NumFOCUS. What advice would you give to someone hoping to turn open source into paid work or a career change?

**Dea:** There are a few ways to get paid for working on open source. Well-known libraries receive grants for specific improvements, and some companies hire maintainers. If you're starting out, it's worth looking into programs like Google Summer of Code. Some other programs are unpaid, like Djangonaut Space, but I've heard it is very good.

**Cailean:** Looking ahead, what are you most excited about in scikit-learn or the wider PyData ecosystem in the next year, especially as more and more data scientists start to use copilots and coding agents in their workflows?

**Dea:** It is wonderful that scikit-learn will become increasingly accessible thanks to LLMs that help propose and evaluate data science pipelines. This will allow people who are not expert statisticians to build and understand models for their data. Moreover, next year and beyond, more and more users will be working with the newer releases of scikit-learn. It is deeply satisfying for me that they will be able to interact graphically with the visualisations I worked on and enjoy an improved user experience.

I see a lot of synergy between agents that can quickly propose a model and users who can efficiently review the agent's work through the pipeline display.

I am also very confident that newer tools in the ecosystem, like skrub, skore and TabICL, will see rapid adoption and help users take their data science models to the next level.

**Cailean:** To close, if you could make one recommendation to a new contributor seeking to get involved in the scikit-learn community today, what would it be?

**Dea:** Find the areas that need the most help, so your contribution is more valuable. As I mentioned earlier, I think the best way to do that is to join the video calls or sprints. That’s how you meet the maintainers and how they can put a face to your name.

Also, AI has made it harder for contributors to get noticed because so much automatically generated code is being submitted. Still, I would say the first thing is to be consistent in your contributions. And always do the best work you can, even when you are volunteering.

## Contribute to Community Voices!
Community Voices celebrates all contributors to scikit-learn -- present and past, technical and non-technical. If you'd like to contribute, please go ahead and get in touch by creating an issue in https://github.com/scikit-learn/blog/issues 
