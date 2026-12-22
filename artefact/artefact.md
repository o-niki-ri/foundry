---
layout: default
permalink: /artefact/
type: 'Project'
title: artefact
description: null
tags: []
status: In Progress
timeFrame: 2026-09-01T00:00:00.000Z -> 2026-12-18T00:00:00.000Z
collaborators: null
---

CSIRAC (one of the first stored-program computers), CSIR, 1949 – Australia never built a computer industry on it

Black box flight recorder, David Warren, 1950s  – Australian authorities showed little interest, so Britain took it and commercialised it

PERC solar cell, Martin Green's team, UNSW, 1980s – scaled by Chinese manufacturers

WiFi's key technology, John O'Sullivan's team, CSIRO, 1990s – adopted by global chip and device makers, but at least CSIRO earned hundreds of millions in patent royalties

World's first photonic CNOT gate, Jeremy O'Brien and the team, UQ, 2003 – the co-founders' expertise scaled in the UK and led to PsiQuantum to be founded in the US



Multi-channel cochlear implant, Graeme Clark, UniMelb, 1978 – the BIG exception: Cochlear Ltd



The moral of the story: If you have a big idea (particularly in hardware and it needs serious $$$), just leave Australia. You can't scale here.

I don't know about you, but that hurts me. The main reason I am doing my PhD is to build something the world needs – gaining a solid physics background and doing some hands-on tinkering to understand what's worth building is my way of becoming capable of that. Earlier this year, I joined Blackbird Foundry's Fellowship. After spending quite a few hours these past six months understanding how big ideas actually get executed, I comprehended how much more there is to building a company than being able to make a product. Deep dives into Blackbird's portfolio companies taught me that the team is the most important factor. But timing is a close second. Why am I telling you this?

Well, we live in a curious age. One might call it an economic cold war (turns out the [people who put more thought into it really do](https://toda.org/publications/policy-briefs-and-reports/report-288-full-text/)). Countries (or rather private companies at this point) competing to win the AI race, scares of resource shortages, export bans. All of this is awful. But frankly ...

what a time to build some advanced tech!

Not only is there more capital going into new technologies by governments and private investors alike (ridiculous amounts actually), but there's also a push for innovation. The AI boom especially gave the hardware community a kick in the butt, cracking open the door to the semiconductor industry for anyone ready to push through. 

So in this piece, I'll make the case that photonics is Australia's chance to break the pattern above. First, I'll discuss why it matters, why we have a chance now, and why photonics. Then, I'll do a reality check on what's happening in Australia. And finally, I'll share my own bet – what and why I want to build here.

## Part 1: The prequel

### The silent sovereign of the modern world

Do you know what this is?

![image](image.png)

A plastic triangle, a tiny bit of gold foil, a slab of germanium, and a paper clip. This, ladies and gentlemen, is the first transistor, the 'most important invention of the 20th century'. That germanium there is a semiconducting material – we can make it conduct or block electricity, or in other words turn it "on" and "off" like a switch at our will. The two states are used as the 0s and 1s of the binary code that is the backbone of virtually every piece of digital technology we own. Of course, they look nothing like the photo anymore. Instead, germanium and the squad (silicon, gallium arsenide, indium phosphide etc.) are carved into mind-blowingly intricate chips with billions of tiny switches. Nowadays, we just call these chips semiconductors and they gave the name to a whole industry. The semiconductor industry.

Understanding that the world would look completely different without this technology is easy. My 95-year-old nan knows that. What I didn't fully understand until I started reading Chip War by Chris Miller is that the semiconductor really is the silent sovereign of the modern world. Jerry Sanders, then the CEO of AMD, called semiconductors "the crude oil of the 1980s", arguing that whoever controlled them would control the electronics industry. He had a good reason to say that. Japan rebuilt its economy post war making chips – first with the help of the US and then surpassing its teacher to deliver the highest quality chips in the world. By the late 1980s, the Pentagon was warning that American weapons depended on Japanese chips. The power of this technology has spread beyond the electronics industry. American chip factories also tied Taiwan, South Korea, Singapore and Malaysia to the US, turning supply chains into dependencies that would matter decades later. And all of this happened when the transistors on a chip were counted in thousands. Today we speak in billions, and the stakes have grown accordingly.



### Own the tech

Because of that, it matters who owns the technology. It's not just about the jobs and profit the industry brings. Whoever owns the technology decides where it's made, who is served first, what gets cut. In a world threatened by export bans, I'd say that cannot be ignored.

Realistically, Australia is not in a position to catch up with the semiconductor industry as it is right now. That's why organisations like Quantum Australia, Sydney Quantum Academy (SQA), and CSIRO, to name a few, are striving to enable the next frontiers like photonics and quantum tech to grow here.

> "Singapore, Spain and China have got full stacks of quite complex, highly secure quantum communications. And I think we may end up buying it from countries we may not want to buy it from." -Cathy Foley, the former Chief Scientist

Australia already tried to buy back the technology that was developed in Brisbane but commercialised in the US by investing in PsiQuantum facilities (at a premium, might I add). That makes the commitment to not falling behind this time real. But an operating site isn't the same as owning a company and its IP. Without ownership, even with the facilities and jobs on our soil, we're just hoping the people at the top (in another country) keep it running. And that's fragile.



### You break me, you break you

The whole semiconductor industry is, in fact, fragile. How ironic. It does command the world, but it also depends on a supply chain that a single earthquake, blockade or export ban can break. The most advanced chips are made more or less by one company – TSMC, on one island, called Taiwan. The machines needed to print them come from one company – ASML in the Netherlands. Nearly every one of those chips sits on an insulating film produced by one company – Ajinomoto, the Japanese MSG producer. (Yes, MSG the seasoning.) Now, if you're like me and have ever wondered why there are so many threats between world leaders that rarely turn into actions, this fragility might be part of the answer. When everyone depends on the same few links, breaking a single one hurts everyone, including whoever breaks it.

So if no one can afford to break the skeleton of the established semiconductor industry, how does anyone new get in? How does Australia become relevant in the whole story? I actually think there's an answer: the same way Japan once did and Taiwan after it – by taking advantage of the moment when the technology changes. And that's right now.



### By the horns

Current advanced chips are capable of incredible computation that allows us to run AI models on them. However, to do that, thousands of those chips need to communicate with each other and access memory on other chips constantly. Most of those communications still happen over copper – not ideal when the goal is to transmit more data faster! The faster we push data through copper, the shorter the distance it can travel. On top of that, it consumes far more power, which ends up as heat, and in turn more energy is needed to cool the system down. The AI boom started pressing on a pain point no one cared (or needed) to sort out before.

-insert bit journey-

That opened the door for many new companies to enter the industry. Many of them are ready to take the bull, that is the data centre market, by the horns. Take Australia's own [Syenta](https://www.syenta.com), for example. Their approach aims to increase the amount of data that can be transmitted using a new way to manufacture those copper connections. Fitting about 4x more connections on the same area, while speeding up the manufacturing process 3-fold compared to the existing standard sounds pretty amazing! But while that's one way of dealing with this problem, I believe the long-term solution calls for a revolution. And it involves light.



# Part 2: The light at the end of the ~~tunnel~~ chip

### Bending light to our will ...

We've been transmitting data over long ranges using optical fibres for decades now. Those distances have slowly been getting shorter. During my teenage years, even our little village in my home country got an upgrade from copper to fibre and suddenly we didn't have to wait a minute for a website to load. Fibres made their way into the data centres too, but mainly to connect servers. 

But why bother? Why rip out the copper cables under the oceans to replace them with optical fibre? Imagine all the time and money that went into this! Well, we switched to fibre mainly because light carries way more data and fades far less than electricity. Electrical signals need amplification every few kilometres (far more frequent than optical signal), which is just not practical when you have an ocean to bridge. Later, we also learnt that one optical fibre can carry dozens of wavelengths at once, each one its own stream of data, making optics even more efficient.

None of that mattered much at short distances. Until now. Enormous amounts of data sprinting around data centres – from GPU to GPU, to memory, back to GPU, then to another rack – have become expensive to sustain. And slow. So the shorter the distance data has to travel in the form of electricity, the better. That's why conversion to optical signals is moving much closer to the chips themselves. If it happens in the same package, we refer to it as co-packaged optics (CPO). And the market is finally ready for people who have dedicated years of research to figuring out how to guide light on chips.

### ... and to our chips

Let's take Ayar Labs, a company out of California, as the perfect demonstration of this. The research behind it started back in the mid-2000s, as a collaboration between groups at the top US universities supported by DARPA. They saw the copper bottleneck coming way before it actually became a tangible problem. A decade later, Alex Wright-Gladstein, an MIT MBA student scouting for a promising invention, convinced two young scientists working on the project, Chen Sun and Mark Wade, to join the MIT $100K Entrepreneurship Competition in 2015. Which they won. From then on, they went all in on the technology, but struggled to find the market. Their main customers were government research programs. They were early. Too early. But then, almost overnight, something changed. That was when copper actually started failing to meet the performance needs. And they were ready, just in time. In March 2026, Ayar Labs raised a [US$500 million Series E, valuing the company at US$3.75 billion](https://ayarlabs.com/news/ayar-labs-closes-500m-series-e-accelerates-volume-production-of-co-packaged-optics/).

-insert ayar labs-

The shift towards optics in data centres (or AI data centres, I should say) has been hard to miss in 2026. Apart from Ayar Labs raising half a billion dollars to mass-produce CPO, here are a few more headlines:

- in February, US giant [Marvell Technology finalised its acquisition of Celestial AI](https://investor.marvell.com/news-events/press-releases/detail/1005/marvell-completes-acquisition-of-celestial-ai) for US$3.25 billion upfront 

- [Nvidia's CPO switches went into full production](https://nvidianews.nvidia.com/news/nvidia-and-supply-chain-partners-expand-capacity-to-accelerate-ai-infrastructure-buildout) with GPU to GPU optics expected in 2028

- [Meta found so few failures in Broadcom's CPO](https://www.broadcom.com/company/news/product-releases/63616) switch that they couldn't even estimate the failure rate (basically telling all the sceptics off)

The CEO of Marvell, Matt Murphy, was blunt about it at Computex 2026, saying that "[CPO] is the only way to continue scaling bandwidth." He also urged the room to think 10 years in the future when "it's a world where a lot of the copper connections are gone." And even if his prediction is radical and rooted in self-interest, I agree with him.

But to get there, there's a lot of innovating to be done in the coming decade. Optics brings about a myriad of challenges that occur when you try to bend light to your will. Getting light onto a chip is fiddly – the fibre that brings it in has to align within a fraction of a micrometre, which makes packaging slow and expensive. Heat changes material properties (like the refractive index) and can shift the wavelength of the light source. That undoes all the effort to fine-tune the components to match the laser wavelength. And unfortunately, existing semiconductor manufacturers' favourite, silicon, is unusually sensitive to heat. As Wade of Ayar Labs put it in an interview for The Circuit, you have to be a little bit [masochistic](https://open.spotify.com/episode/429csAo4gTEeIsiIgXloBY?si=017P-u_MTlafWgpvnsVeew&utm_source=sms&ct=312&pi=R1bUunrtT3Wn8&t=312) to go into optics.

Luckily, I am. And I honestly think that the problems are the best part. That 'unfortunately' for established foundries loses its 'un' for young people, companies and countries that are willing to invest in innovation. The moment a technology is still being figured out is when newcomers can slip in. Japan and Taiwan didn't get in by copying a finished industry. They got in while it was still developing.

Every challenge that light shines on can be someone's future company. Turns out several have an Australian address already.



# Part 3: Light down under

### The landscape

First problem, first company: silicon is terrible at producing light. So we need external sources of light. [BluGlass](https://bluglass.com) provides that. They make gallium nitride laser diodes that span the violet-to-blue part of the electromagnetic spectrum. Silicon chips and most fibres are best fit for IR wavelengths, especially over hundreds of kilometres. But working with IR is a pain in my experience – you can't see the beam and you can get burnt really badly! And for a less whiny reason, shorter wavelengths allow for smaller components. So I'm pretty bullish on using visible wavelengths, even if it's still unconventional. For the shorter distances, like inside data centres, fibre is already good enough in the visible range. 

[Lumina](https://www.luminacorp.com) is commercialising on-chip guiding of visible light here, and even lists data centres among its target markets. Another recently launched startup understands that opportunity – [Microcomb](https://microcomb.ai/) is working on chips that turn one laser wavelength into many channels. Those can be sent as different streams of data in the same fibre. Because of that, one chip could replace a rack of lasers. Who doesn't want that (except the laser providers)?! These prove Australians are reaching for the horns. But I don't think they can succeed alone.

### Are we learning?

This brings me back to the very beginning of this article – the technology developed on this beautiful rock surrounded by oceans that never fully made it here. I saved the example of [Finisar Australia](https://finisarwss.com) for this part. They pioneered liquid-crystal wavelength selective switches, which are the traffic controllers of telecom fibre networks. They send each incoming wavelength to a different output fibre without converting light to electricity. To make it clear, about [half of the world's internet traffic](https://www.ownedcore.com/aumanufacturing/the-sydney-factory-with-a-hand-in-half-the-worlds-internet-traffic) is routed by Finisar's devices. I bet there are few of us who know that. Now, that same technology found a place in optical circuit switches (OCS) in AI data centres. Apparently, [the market is going crazy](https://semiengineering.com/all-ai-data-center-interconnects-will-be-optical-within-5-years/) for OCS right now, because it has been shown to save power and cuts delays in GPU-to-GPU data transmission. 

But there's a twist. These OCS are sold by Coherent, a US company. In fact, Finisar Australia has been foreign-owned since 2006, just five years after it was founded as a startup called Engana. While the Sydney operations still build world-class hardware, the ownership and profits belong to the US owner. Australia innovates, overseas scales.

Engana's story has already been written. And its co-founder, Simon Poole, is certain selling the company early on was one of the crucial steps towards its success. But the right decision for the company still cost Australia the ownership. All because scaling here would be a terrible business decision. So how do we enable companies to do more than just innovate here? First, we need to understand where the problem is.

### The loop of doom

It's a simple, annoying loop. I haven't been around to see it happen myself, but every person I spoke to, every report that I read suggests the same – there's little manufacturing here, so there are few mid-career experts who have experience in taking a product from a lab to a factory. There are also too few customers nearby to test products on. So startups are better off moving elsewhere to scale. Then there's too little funding, the industry stays small and we're back at the beginning.

![loop_thirds](loop_thirds.png)

The missing mid-career engineers are a pain point the [national semiconductor roadmap](https://s3b.au/National-Semiconductor-Roadmap.pdf) keeps coming back to: "With limited domestic manufacturing, Australia does not develop required talent organically." 

The most annoying part is that everyone is doing the sensible thing, so the loop is essentially powered by risk aversion. The government and private investors aren't going to fund facilities no one has the expertise to run. Experienced engineers aren't going to move to Australia for jobs that don't exist. Customers aren't going to buy into untested local hardware. (Especially with cheaper alternatives only a click away.) And startups aren't going to risk falling behind just to stay in Australia, far away from customers who'd give them feedback.

But I truly think the shift to photonics that's happening right now has a sharp enough edge to cut the loop. While production of photonic integrated circuits (PICs) is happening elsewhere already, even TSMC is only now starting to mass-produce CPO. The exact way of incorporating photonics into the industry is not yet known, so nobody has locked it in yet. That's why we shouldn't give up before we even start. However, we can't just cut it anywhere. I can't see how we can just grow an industry out of nothing without the kind of decades-long state backing Taiwan had. But we can put more effort into supporting startups to scale here. The only place to make the incision is before they leave. 

![loop_cut](loop_cut.png)



### Let them scale

Of course this isn't a revolutionary idea. Many people with the same aspirations as me were thinking about it when I was probably still playing with Barbies on the other side of the world. Searching for how Australia supports capital-hungry startups, here's what I dug up:

- National Reconstruction Fund (NRF)

    A roughly A$15 billion government fund set up to build up Australian manufacturing in some priority areas (including semiconductors, defence, space). The investments include Syenta, Silicon Quantum Computing, and Morse Micro. Syenta recognised NRF as one of the reasons they "will be able to grow the company globally while keeping [their] roots in Australia," while the fund also received praise from Alejandra Romero of Main Sequence Ventures according to a recent [report on Photonic and Quantum Technologies](https://optics.org.au/resources/Documents/ANZOS_PhotonicsQuantumTechnologies_AustraliaNewZealand_IndustryReport2026.pdf). So far, the return on investment has [exceeded expectations](https://www.startupdaily.net/topic/politics-news-analysis/the-nrfs-investment-returns-are-almost-as-good-as-your-super-funds/).

- R&D Tax Incentive

    Gives companies back a part of what they spend on R&D. My first reaction when someone told me about it at a get-together was "Hell yeah, Australia!". Cash back for R&D before revenue? Where do I sign up? (It does sound exploitable, though.) Even better, it covers both the experiments themselves and the work around them like trial production and testing which are expensive and crucial for scaling. But the government plans to change it. Starting mid-2028, the cash would stop after a company's first ten years, which is about how long it took Ayar Labs to find its moment. On top of that, it will only cover the direct R&D and no longer the activities that are crucial for scaling. Correct me if I'm wrong, but this incentivises staying in the research phase, which is where we are stuck anyway.

- favourable tax on capital gains for investment in startups

    From July 2027, most capital gains will be taxed more, but a 50% discount for investments in startups will be kept if the proposal passes. That surprised me. Backing young companies is about the riskiest investment there is (quite close to gambling, really). As Nadia Court, the strategic technical advisor to the Semiconductor Sector Service Bureau (S3B), told me, one of the greatest Australian weaknesses is risk aversion when it comes to long term investment. Rewarding investment in startups while tightening everything else looks like a small but deliberate nudge to disconnect the battery that powers the loop of doom.

Looks like the money is there. It just needs a strong push from research to building. Speaking of which, there's something I wish more people understood:

### papers ≠ productivity

Full disclosure – I'm an academic right now, so I'm about to criticise the place that pays my stipend. And I'm not above it. I published a paper this year, and I'm proud of it. It may be useful to 50 people in the field, but not much beyond that. And that's the destiny of most papers. Hoping for a serendipitous breakthrough is the accepted way of making scientific progress.

But let's face it. It's what makes academia comfortable. There's virtually no risk. Yes, you ought to publish (a broken system anyway, but that's a whole new story). Other than that, there's very little (good) pressure. You go to the lab, try your best, maybe discover something. Too rarely does that discovery lead anywhere that justifies the money spent on it. Most PhD students I've talked to are doing it just because it was the safest next step, without much thought for what comes after.

For me, it was a safe way into photonics, quantum engineering, and most of all into Australia. I didn't have the background to walk straight into an industry that increasingly expects you to understand quantum mechanics and get a visa at the same time. Safe, but not aimless. It was a deliberate way in, and I'm already planning the way out.

Simon Poole told me that about 80% of photonics funding goes into research. In his mind, the photonics research expertise in Australia is world-class already. If he's right, then we only need a kick in the butt to launch it into useful businesses.



# Part 4: Newbie makes a bet

### Taxpayer money down the drain

It was a lovely mid-week afternoon. I was drinking coffee and casually chatting to people at a Quantum Australia event when a woman asked me about my background and my scholarship. She was utterly shocked when I told her SQA funds me without requiring me to stay in Australia after I finish the PhD. "I just can't believe the taxpayer money is spent so aimlessly!" (My version of what she said.)

Reasonable, I'd say. Australia trains people, then they leave. Just like Australia invents, and then someone else owns the technology. Same loop, different cargo. But forcing people to stay is never a good strategy. You can only give them something worth staying for. So here's my answer to her: I'm staying. The rest of this is how I intend to make it worth SQA's investment.



### Switcheroo

In my fourth year of undergrad (in chemistry, by the way), I took a course on molecular magnetism. I was so impressed that a single molecule could be a magnet. But then it got better. There are ways to make those tiny magnets 'remember' their states, which means we can use them as memory. Memory for quantum computers. So those weren't just sci-fi after all. From that insight on, I wanted to be involved in building quantum computers, one way or another.

Fast forward to when I was spending my days in a cleanroom, fabricating Josephson junctions (basically the transistors of superconducting quantum computers). As cool as superconductivity is (literally – 4 K for my devices), it just seemed way too complicated to scale the technology. So I went looking for another way. And I found light.

So far, I've presented light as the messenger carrying information between chips, racks and continents. That's already amazing, and it's what lets the industry plug light into the systems we have today. Even in the quantum world, light is already used in practical quantum communications protocols. But I think light can do far more. I think that in the future, we won't have to worry about transforming electric signals into light. We'll use light from the get-go. The first step towards that is happening right now. It's CPO, where electricity and light get to chat as close to the chip as possible.

To make it clear why a quantum scholarship ending up in data centres makes sense: quantum and classical photonics are built from the same parts – light sources, waveguides, modulators, detectors. They are even made in the same factories. PsiQuantum, for example, makes its chips at [GlobalFoundries](https://www.psiquantum.com/news-import/psiquantum-and-globalfoundries-expand-silicon-photonics-partnership) using photonic lines that were scaled up for telecom and data centre interconnects with companies like Broadcom, Nvidia and Ayar Labs as their partners. When it comes to scaling quantum photonics, capabilities we build now will be indispensable later. The same hexagonal boron nitride (hBN) that hosts single photon emitters for quantum tech also protects semiconductors in classical modulators. So if Australia really wants its own quantum future, it first needs a photonics industry that makes money today. CPO is that industry.



### The translator

While light is in fact an electromagnetic field, it doesn't talk to electricity directly. If we want those conversations to happen, we need to translate for them. There's a lot of translating needed in CPO. And matter is the translator.

Modulators are made of materials whose optical properties change when a voltage is applied. That's how we write electrical signals onto light. To do the reverse, we use photodetectors. Those absorb photons and spit out electrons. A big chunk of the energy goes into these conversations in all sorts of optical interconnects. So the better the translators, the cheaper the computation.

If we're talking about scaling a technology, it's only fitting to ask: what makes a good translator? Knowing I didn't want my research to stay in the lab, I came up with this *I'm looking for*:


- Doesn't get too excited

    My experience with superconductors has taught me how important it is for technology to work at room temperature. I mean on top of being expensive, how impractical is it to wait for hours for a cryogenic setup to cool down to a few kelvin just to do a measurement that has a slight possibility of working?! And it only gets worse when you've got tens of samples to test as you try to optimise fabrication conditions to scale a method. So I'd much prefer to work at room temperature.

- Materially available

    There are methods to make the fanciest of materials using special elements. For example, the synthesis of molecular magnets that sparked my interest in quantum is complex and often includes rare-earth elements. Incredible for exploration in research, but inconvenient for products.

- Clear boundaries and stable

    When materials don't react with everything they're exposed to, like air or water, it's much easier to work with them. Especially when you have to keep clean interfaces like in computing hardware. As a chemist by education, I know it's much easier to start with an inert material and find the one thing that reacts with it than to protect a reactive material from oxygen, water and alcohols at every step.

- Social butterfly

    I think we've established by now that the processes to make advanced chips take decades to develop and there are very few companies that can afford the equipment to do so. We can't expect the technology to change overnight. Therefore, we need to consider the ease of integration of frontier technologies with the existing ones. That's really clear when we talk about CPO – using existing chip architecture, but putting optoelectronic components right next to them to transform electric signals into optical ones.

- Non-toxic

    This is more of a personal preference. Of course, even if the final material itself is not toxic, certain steps in the fabrication may still require toxic chemicals to be used.



### Layers

And so I landed on layered materials. More accurately, van der Waals (vdW) materials. They got their name from the forces that hold the layers together, the van der Waals forces. These are relatively weak in comparison to the forces within the layer (chemical bonds). They can be broken easily, which is the reason we can physically exfoliate single layers to get what we call 2D materials. It sounds fancy, but the way we do it is using Scotch tape. Yes, I couldn't believe it until I started doing it myself. It turns out, you can peel a single layer of graphene off a flake of graphite (that's right, the stuff in your pencil) with this method – [the 2010 Nobel Prize in Physics](https://www.nobelprize.org/prizes/physics/2010/summary/), by the way.

Why is this important? The layered structure allows for atomically smooth surfaces, which means integration with other substrates, like advanced chips, doesn't require lattice matching. And because there is a whole range of vdW materials, we get to choose them for their properties – some are electrically conductive, some insulating, some semiconducting. Van der Waals materials are already proving useful in CPO. Two European startups use graphene in their optical devices – [Black Semiconductor](https://www.blacksemi.com/technology), a German startup, works on CPO, and [CamGraPhIC](https://www.camgraphic-technology.com), a UK-Italy duo, works on optical interconnects.

To put it in perspective, Ayar Labs' [2025 TeraPHY](https://ayarlabs.com/teraphy/) chiplet moves 4 Tb/s in each direction, or 32 Gb/s per wavelength. CamGraPhIC's [2026 paper](https://nms.eng.cam.ac.uk/publications/pdf/67%20GHz%20graphene%20electro-absorption%20modulators%20on%20silicon%20with%2080%20Gbs%20C-band%20and%2040%20Gbs%20O-band%20NRZ%20data%20rates.pdf) reports [graphene modulators](https://en.wikipedia.org/wiki/Optical_modulator) with 80 Gb/s (C-band) and 40 Gb/s (O-band) rates. Based on this, graphene allows for a slightly faster data transmission in the O-band. What really makes graphene's case, though, is that it is [copes better with temperature changes](https://pubs.acs.org/apchd5/article-abstract/3/9/1564/1261063/Athermal-Broadband-Graphene-Optical-Modulator-with?redirectedFrom=fulltext), and that vdW materials are easy to integrate. But CamGraPhIC's solution is still a lab demonstration. Before we can compare the two technologies fairly, graphene needs to make it out of the lab.

For the time being, I primarily work with insulating hBN and graphene. But there's a selection of other ones to choose from. Stacking them together makes heterostructures, which have been shown to be pretty good translators.

# Part 5: The thesis

### CPO with van der Waals heterostructures

The main things we need for CPO are to:

1. convert electrical signal to optical signal,

2. convert optical signal to electrical signal,

3. guide light on the chip,

4. get light on and off the chip, and

5. have a light source.

All that has to integrate in the package with advanced chips. So if we can make every part using materials that don't struggle to fit in (ahem, vdW materials), we're onto something.

Funnily enough, most of these have already put down roots in Australian research groups. I'll only name a few here:

- A group at RMIT published a [wafer-scale printing method for a 2D semiconductor](https://www.nature.com/articles/ncomms14482). 

- My group at UTS works on guiding light on chips, as well as getting it on and off. We also make photon sources, although they are more applicable to quantum technologies. 

- Not only are there many other groups working on silicon and hybrid integrated photonics, but we also have the [Integrated Photonics and Applications Centre (InPAC)](https://www.rmit.edu.au/research/centres-collaborations/integrated-photonics-and-applications-centre) in Melbourne, meant to bridge the gap between research and industry. 

- Groups at the [University of Melbourne](https://advanced.onlinelibrary.wiley.com/doi/10.1002/adom.202001854), [ANU](https://pubs.acs.org/aamick/article-abstract/10/50/43291/1208935/High-Efficiency-Monolayer-Molybdenum-Ditelluride?redirectedFrom=fulltext) and [RMIT](https://advanced.onlinelibrary.wiley.com/doi/10.1002/adma.202004247) have published work on photodetectors, although mostly focused on infrared sensing applications. 

As for light sources – apparently there's an ongoing debate in the CPO community about whether light sources should be external lasers or on-chip components. The main issue with on-chip light sources is that they are too close to the data party. It gets hot there. And that can disturb the emission. No sufficiently robust sources have been implemented yet, so current efforts go into external laser architectures. This would probably be the sensible first generation of devices with vdW materials as well. But groups at ANU have demonstrated [electrically driven vdW light sources](https://pubs.acs.org/aamick/article-abstract/10/50/43291/1208935/High-Efficiency-Monolayer-Molybdenum-Ditelluride?redirectedFrom=fulltext), too, so fully on-chip devices could be possible. And if we can do that, then items 1 and 5 from the list above merge into a single component.

So there you have it. We basically have all the physics for the crucial components of vdW CPO covered in Australia (probably with some more data-centre-focused counterparts from overseas labs that we could be inspired by). It's only a matter of whether and when we focus our efforts into bringing them together into the real world.

To do that, the parts cannot stay confined in separate research labs.

# Part 6: The sequel

The time we live in shouldn't be taken for granted. History suggests there are few shifts in technology like this in one's lifetime. So we need to seize the opportunity. Not just by discovering more, but also by building on the discoveries we've already made and scaling them for younger generations to have scaffolding to build on.

Co-packaged optics is that opportunity. The opportunity for Australia to break the loop, bring research out of the labs and scale it into world-class products. The physics is here. The money can be if we nudge it towards building companies. It's only a matter of people willing to take the last, unglamorous stretch to make the technology make money, not just papers. And to stay while they do it.

I'm picking a thesis that could become a company rather than a paper read by 50 people. While CPO's moment is now, vdW materials might be too early. Also fine. What matters is that you're still around when the moment comes. And whatever we learn on the way can be leveraged then.

If you're working on any piece of this, from growing vdW materials at scale to packaging to keeping startups in Australia, I'd love to talk. There are heaps of conversations to be had. Long ones as well, since the team is number one. Better get started.

