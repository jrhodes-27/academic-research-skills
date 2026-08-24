# Racial Threat and Presidential Voting in Elections with Black Candidates

**A literature-state memo for project scoping**

Prepared for: Jesse H. Rhodes (UMass Amherst) and collaborator
Date: 2026-08-24
Produced with: `deep-research` (ARS v2.10.0), `lit-review` mode — bibliography → verification → synthesis
Status: **Draft for review.** Not a finished literature review; a map of the terrain plus a candid assessment of where the project is exposed.

---

## 0. Scope, method, and honest limits

**The question I researched.** What does the current literature say about the effect of racial threat — operationalized as local percent Black — on vote choice in U.S. presidential elections, with particular attention to (a) elections featuring Black candidates and (b) whether contextual threat interacts with individual-level racial predispositions such as racial resentment and FIRE?

**Scope decisions I made without asking** (flag any you'd reverse):

1. **U.S.-focused**, with two non-U.S. exceptions kept because they bear directly on identification (a U.K. RDD on minority electoral victories; the England contextual-attitudes work is noted but not developed).
2. **Political science and political sociology**, not the criminology racial-threat tradition (policing, incarceration, punitive policy). That literature is large and shares Blalock's ancestry, but its dependent variables and its measurement conventions are different enough that folding it in would dilute the memo. Flagged in §5 as an option.
3. **Vote choice is the focus, but turnout is treated as a co-equal channel**, because several of the strongest studies find the contextual effect on the participation margin rather than the choice margin.
4. **Both the "level" and the "change" versions of racial context** are in scope, because the distinction turns out to matter a great deal for what you should expect to find.

**How the evidence was gathered, and the limitation you need to know about.** This session's network policy blocked direct access to Semantic Scholar, OpenAlex, and Crossref APIs, and to publisher domains (Wiley, SAGE, Cambridge, Chicago, ScienceDirect). **I could not read a single full text and could not run programmatic citation verification.** Every work below was confirmed to exist by retrieving indexed search results that returned a matching publisher or journal landing page, and bibliographic details (volume, issue, pages) come from those indexed records and result summaries rather than from the articles themselves. Substantive characterizations of findings come from abstracts and indexed summaries.

Practical consequence: **treat page numbers and one-sentence findings as high-confidence-but-unverified, and re-check anything you quote.** Items where I have residual doubt are flagged inline with ⚠. Nothing in this memo is a citation I generated from memory without a corresponding retrieved record — but abstract-level reading is not article-level reading, and the difference will matter in a few places I flag.

---

## 1. Executive summary

1. **The racial threat hypothesis is one of the oldest and least settled propositions in the study of American racial politics.** Key's black-belt observation and Blalock's power-threat formalization have generated seventy-five years of work in which the same measure — local percent Black — has produced positive, null, and negative coefficients depending on unit of analysis, region, era, outcome, and specification.

2. **The Louisiana exchange of the 1990s is still the field's cautionary tale.** Giles and Buckner found percent Black predicted white support for David Duke; Voss showed the result depended on aggregation choices and controls, and did not survive his respecification. The exchange is not a historical curiosity — it is the template for how a "percent Black" finding gets attacked.

3. **The literature moved from "does context matter?" to "under what conditions."** Socioeconomic composition of the white community (Oliver and Mendelberg), the interaction of diversity with SES context (Branton and Jones), the degree of local segregation (Zingher and Thomas), and national issue salience (Hopkins) all condition the effect. Unconditional percent-Black models are now a hard sell.

4. **The best-identified evidence is about proximity and change, not levels.** Enos's Chicago public-housing demolition study and his commuter-train experiment both find threat effects — but they identify off *exogenous change in proximity*, not off cross-sectional percent Black. That is a different estimand than the one a cross-sectional percent-Black design recovers.

5. **The most consequential recent finding for your design is Anoll, Davenport, and Lienesch's APSR piece**: geographic, social, and psychological racial contexts are cross-cutting rather than nested in the U.S., and **social and psychological contexts carry more political influence than geographic context.** A design that measures only geographic context is measuring the weakest of the three.

6. **There is real, published evidence of contextual threat in Obama-era presidential voting — but it is thin, and it is almost entirely from 2008.** Donovan found white support for Obama declined as district Black population rose. Teigen, Shaw, and McKee found the effect is conditional on density: threat in rural high-minority settings, contact in urban high-minority settings. Stephens-Davidowitz found area-level racially charged search behavior cost Obama roughly four points nationally in both 2008 and 2012. That is close to the whole direct corpus.

7. **The interaction you want to test — contextual threat × individual racial predispositions on presidential vote choice — does not appear to have a canonical published test.** I searched for it several ways and did not find one. The closest relatives are Kinder and Mendelberg (racial *isolation* increases the political potency of prejudice on racial policy opinion — note the sign runs opposite to a threat-activation prediction), Baybeck (Black electoral strength affects white attitudes only among whites with reason to fear economic competition), and Newman, Shah, and Collingwood (local Latino growth activates latent anti-immigrant sentiment only after Trump's inflammatory rhetoric made it nationally salient). **This is your opening — and also your risk, because a gap this clean in a literature this old usually means someone tried and got nulls.**

8. **The 2024/Harris literature is embryonic and mostly not about context at all.** What exists is individual-level and intersectional: racial resentment and sexism in evaluations of Harris (Knuckey and Kim on 2020), racial resentment plus FIRE plus hostile sexism (Riley and Peterson), identity-salience experiments (PLOS One 2026), and a special issue of *Ethnic and Racial Studies*. **I found no published contextual/percent-Black analysis of the 2024 presidential vote.** Genuinely open ground.

9. **Your hardest identification problem is not threat — it's separating candidate race from racialized partisanship.** Knuckey and Kim's finding that racial resentment and sexism predicted Harris evaluations *but not much differently than they predicted Biden, Obama, and Clinton evaluations* is the single most dangerous result for this project. If racial attitudes now predict the vote for any Democrat, then "racial threat interacts with racial resentment in an election with a Black candidate" needs a non-Black-candidate comparison election or it cannot support the claim it appears to make. Design around this from day one.

---

## 2. The theory and its evidentiary record

### 2.1 Origins

The lineage runs from V. O. Key's *Southern Politics in State and Nation* (1949) — white racial conservatism concentrated in black-belt counties — through Hubert Blalock's *Toward a Theory of Minority-Group Relations* (1967), which formalized power threat: as a subordinate group grows relative to the dominant group, the dominant group perceives competitive threat and responds with hostility and control. Blalock's framework supplies the functional form most of this literature implicitly assumes (monotonic, possibly accelerating in group size) and the mechanism (competition over political and economic position).

Two things are worth noting at the outset. First, Blalock's theory is about *relative group size and competitive position*, which is why percent Black became the workhorse measure. Second, the theory has an equally old rival in Allport's contact hypothesis, which predicts the opposite sign from the same measure. **Percent Black is therefore a measure on which two major theories make opposite predictions**, and any finding needs an argument for why one mechanism dominates in the specific setting.

### 2.2 The Louisiana exchange, and the field's first credibility crisis

- **Giles and Buckner (1993)**, *Journal of Politics* 55(3): 702–713, "David Duke and Black Threat: An Old Hypothesis Revisited," used the 1990 Louisiana Senate race and found percent Black positively associated with white support for Duke, net of SES controls. Notably, even they concluded the threat dynamic could no longer play its historic central role in southern politics.
- **Giles and Hertz (1994)**, *APSR* 88(2): 317–326, "Racial Threat and Partisan Identification," extended this to partisan change: pooled time-series of Louisiana parish registration data, 1975–1990, with higher Black concentration predicting white Democratic decline and Republican gain.
- **Voss (1996)**, *Journal of Politics* 58(4): 1156–1170, "Beyond Racial Threat: Failure of an Old Hypothesis in the New South," attacked the result on method: measurement error, omitted-variable bias, inappropriate aggregation of urban areas, and OLS on grouped data. His GLS reanalysis found whites in racially heterogeneous parishes no more likely to support Duke; suburban whites were the Duke constituency. A **Comment** by Giles and Buckner appears in the same issue (58[4]).

Why this matters to you in 2026: the Voss critique is *entirely about specification and aggregation of a percent-Black measure*. Every one of his objections is live in a modern county- or ZIP-level design. A reviewer who knows this literature will read your identification strategy as a response to Voss whether or not you frame it that way. **Frame it that way.**

### 2.3 The conditional turn: "it depends," and on what

The post-1996 literature is largely a search for the conditioning variables.

- **Glaser (1994)**, *JOP* 56(1): 21–41, "Back to the Black Belt": merging county census data with 1980s NES, racial environment strongly affected racial-*political* attitudes but had little effect on measures of prejudice, and the effect was concentrated among those most exposed to Black political progress. **The distinction between political attitudes and prejudice is a real one and it recurs.**
- **Taylor (1998)**, *ASR* 63(4): 512–535, "How White Attitudes Vary with the Racial Composition of Local Populations: Numbers Count."
- **Oliver and Mendelberg (2000)**, *AJPS* 44(3): 574–589, "Reconsidering the Environmental Determinants of White Racial Attitudes": argued prior analysts got it mostly wrong, and that the more powerful environmental influence is **the socioeconomic composition of the local white community**, not racial composition.
- **Branton and Jones (2005)**, *AJPS* 49(2): 359–372: the relationship between diversity and racial attitudes is **conditional on socioeconomic context** — diversity in high-SES environments does not produce what diversity in low-SES environments produces.
- **Baybeck (2006)**, *JOP* 68: 386–396, "Sorting Out the Competing Effects of Racial Context": Black electoral strength affects white racial attitudes **only among whites with reason to fear economic competition**. ⚠ volume/pages from an indexed record, not the article.
- **Gay (2006)**, *AJPS* 50(4): 982–997, "Seeing Difference": relative economic status of groups within a diverse area drives intergroup attitudes — here, Black attitudes toward Latinos. Establishes that "context" is economic-relational, not merely compositional.
- **Cho and Baer (2011)**, "Environmental Determinants of Racial Attitudes Redux: The Critical Decisions Related to Operationalizing Context," *American Politics Research*: an explicit treatment of how operationalization decisions drive results.
- **Zingher and Thomas (2014)**, *Social Science Quarterly* 95(4): 1137–1154, "The Spatial and Demographic Determinants of Racial Threat": whites in **diverse but segregated** environments show greater threat response than whites in diverse but integrated ones; results are contingent on both the geographic unit and the within-unit distribution, and **omitting segregation introduces omitted-variable bias into most analyses in this literature.** This is one of the most directly actionable pieces for your design.
- **Hopkins (2010)**, *APSR* 104(1): 40–60, "Politicized Places": local demographic change provokes hostility **when national rhetoric makes the group salient**. Twelve geocoded surveys, 1992–2009. The politicized-places logic is the best available explanation for why this literature's findings are so unstable across time: contextual effects switch on and off with national salience. See also Hopkins, "National Debates, Local Responses," *BJPS* (2011).

### 2.4 The causal-identification turn

- **Enos (2014)**, *PNAS* 111(10): 3699–3704, "Causal Effect of Intergroup Contact on Exclusionary Attitudes": randomized Spanish-speaking confederates onto Boston-area commuter trains; contact *increased* exclusionary attitudes in the short run. (A correction was published in *PNAS* in 2019; ⚠ I could not read either the original or the correction, so check what the correction changed before citing the magnitude.)
- **Enos (2016)**, *AJPS* 60(1): 123–142, "What the Demolition of Public Housing Teaches Us about the Impact of Racial Threat on Political Behavior": the 2000–2004 Chicago demolitions displaced 25,000+ African Americans; after removal of Black neighbors, nearby white turnout fell by over 10 points, with effects a function of outgroup size and proximity, and proximity also associated with conservative voting. Enos reads this as evidence that racial threat operates through attitude change rather than selection.
  - **You must know about the dispute.** An anonymous memo alleged undisclosed deletion of roughly 850 precincts and other data-handling problems. Per *Retraction Watch* (March 2023), **two journals dismissed the allegations**, and Harvard's Committee on Professional Conduct reviewed and dismissed the document. Enos posted a response memo (October 2022). There is no retraction or correction to the AJPS article that I could find. Cite it normally; be aware that a hostile reviewer or a public audience may raise it, and be ready to state the resolution accurately.
- **Enos (2017)**, *The Space Between Us: Social Geography and Politics*, Cambridge UP: the synthesis. The politically consequential features of an outgroup are **size, physical proximity, and degree of segregation** — a three-part specification, not a one-part one.
- **Zonszein and Grossman (2024)**, *APSR* 118(3): 1556–1562, "Turnout Turnaround: Ethnic Minority Victories Mobilize White Voters": U.K. RDD across four general elections; constituencies narrowly won by a minority candidate see 4.3-point higher turnout in the next election, driven by majority-white constituencies. **A clean identification of threat-driven white mobilization triggered by minority political success rather than by population share** — directly relevant to the "Black candidate" half of your question.
- **Thompson and McCabe (2025)**, *PNAS*, "The importance of local racial demographic changes in democratic erosion in the mass American public": four experiments over three years; priming national diversification among white Americans **in localities that experienced Black population increase or white decline** produced more extreme antidemocratic and violent sentiment. This is Hopkins's national-salience × local-change interaction, run experimentally, on a democracy-relevant outcome. ⚠ authorship and framing from indexed summaries.

### 2.5 What the field currently believes

My reading of the state of play:

- **Change and proximity beat levels.** The credible causal estimates come from change (demolitions, in-migration, minority electoral victories) and from proximity/segregation, not from cross-sectional percent Black.
- **National salience gates local effects.** Hopkins's mechanism is now close to consensus, and it implies contextual effects should be *larger in high-racial-salience elections*. That is an argument in your favor for 2012 and 2024.
- **Contact and threat coexist and are separated by structure.** Segregation appears to be the switch: proximity plus segregation yields threat; proximity plus integration yields something closer to contact (Zingher and Thomas; Enos 2017; Teigen, Shaw, and McKee).
- **Geographic context may be the least important context.** See §5, Issue 2.

---

## 3. Racial threat in presidential elections with Black candidates

### 3.1 The direct evidence (2008 and 2012)

This is a surprisingly short list.

- **Donovan (2010)**, *Political Research Quarterly* 63(4): 863–874, "Obama and the White Vote": Obama increased the Democratic share of the white vote, but gains were concentrated among white voters in places with **smaller** African American populations, and the probability a white voter supported Obama **declined as the Black population of the respondent's congressional district increased.** Explicitly framed as consistent with racial threat. This is your closest single antecedent.
- **Teigen, Shaw, and McKee (2017)**, *Research & Politics* 4(2), "Density, race, and vote choice in the 2008 and 2012 presidential elections": ZIP-code density × racial composition interaction in the 2008 and 2012 CCES. **For white voters in racially diverse settings, support for Obama increased as density increased** — threat in rural high-minority settings, contact in urban high-minority settings. For Black voters, spatial and racial context had essentially no effect. This is, as far as I can find, the most direct existing test of a contextual-moderation model on the Obama vote, and **it moderates by density rather than by racial predispositions.** Read it first; it is closest to what you propose to do.
- **Stephens-Davidowitz (2014)**, *Journal of Public Economics* 118: 26–40: area-level racially charged Google search rates as a proxy for local racial animus; robust negative predictor of Obama's vote share in 2008 and 2012 net of Kerry 2004, implying a cost of roughly four percentage points nationally in both elections. **This is an area-level racial-attitudes measure rather than a percent-Black measure**, which makes it an interesting alternative or complement to survey-based moderators, and a natural robustness check on any contextual story.
- **Highton (2011)**, *PS: Political Science & Politics*, "Prejudice Rivals Partisanship and Ideology When Explaining the 2008 Presidential Vote across the States": state-level prejudice strongly related to the 2008 non-Black vote; the influence of prejudice on voting in 2000 and 2004 was modest at best, implying **the effect was triggered by Obama's presence on the ballot.** (⚠ Note: I initially expected this in *Political Behavior*; the retrieved record places it in *PS*. Verify.)
- **Chamberlain (2011)**, *Social Science Quarterly*, "Racial Threat or Racial Contact? How Race Affected Third-Party Presidential Voting in the Antebellum North": useful for framing the threat/contact tension in presidential voting specifically, in a very different era.

### 3.2 The Obama-era attitudes literature (large, individual-level, non-contextual)

This is where the volume is, and it is almost entirely context-free.

- **Tesler and Sears (2010)**, *Obama's Race: The 2008 Election and the Dream of a Post-Racial America*, Chicago: 2008 more polarized by racial attitudes than any prior presidential election on record, with racialization running in both directions — resentful opposition and racially liberal support.
- **Tesler**, "The Return of Old-Fashioned Racism to White Americans' Partisan Preferences in the Early Obama Era," *JOP*: Obama activated blatant prejudice, not merely symbolic racism.
- **Knuckey and Kim (2015)**, *Social Science Quarterly* 96(4): 905–922: racial resentment and old-fashioned racism in 2012 white vote choice, estimated separately for southern and nonsouthern whites. Your most direct 2012 antecedent on the attitudes side.
- **"The decline in the white vote for Barack Obama in 2012: Racial attitudes or the economy?"**, *Electoral Studies* (2014): the 2008→2012 white decline was driven **more by economic evaluations than by racial attitudes**; racial attitudes remained significant for direction but with smaller impact than 2008, with an additional racial-attitudes effect on *turnout* in 2012. ⚠ I could not confirm authorship. **This finding is directly adverse to a strong racial-attitudes story for 2012 and you should engage it early.**
- **Schaffner (2011)**, *Political Psychology* 32(6): 963–988, "Racial Salience and the Obama Vote": whites for whom race was salient were substantially less likely to vote Obama, **particularly if they also held racially conservative views** — an individual-level interaction very close in spirit to what you propose to do contextually.
- **Segura and Valenzuela (2010)**, *Presidential Studies Quarterly* 40(3), "Hope, Tropes, and Dopes": Obama's race mattered less among Latinos than among non-Hispanic whites, despite similar expressed racial sentiment — a disconnect between sentiment and vote.
- **Hopkins (2009)**, *JOP* 71(3): 769–781, "No More Wilder Effect, Never a Whitman Effect": relevant if you rely on survey-reported vote for a Black candidate; he finds a Wilder effect only through the early 1990s.
- **Kinder and Sanders**, *Divided by Color* (1996), and **Jardina**, *White Identity Politics* (Cambridge, 2019), for the two dominant framings of the individual-level construct: out-group resentment versus in-group white identity. Jardina's construct is *activated by perceived group threat*, which makes white identity a natural third moderator alongside racial resentment and FIRE.

### 3.3 The mobilization channel

Do not treat vote choice as the only outcome.

- **Krupnikov and Piston (2015)**, *Political Behavior* 37(2): 397–418, "Racial Prejudice, Partisanship, and White Turnout in Elections with Black Candidates": a prejudiced strong Democrat facing a Black Democratic candidate experiences decision conflict and is more likely to **abstain**. Tested on 2008. **If this is right, a vote-choice-only design misses a large part of the prejudice effect and may attenuate your interaction.**
- **Enos (2016)** finds the racial-threat effect on **turnout** first and vote choice second.
- **Zonszein and Grossman (2024)** find threat-driven **turnout** mobilization.
- **Bobo and Gilliam (1990)**, *APSR* 84(2): 377–393, and **Gay**, "The Effect of Black Congressional Representation on Political Participation," *APSR* (⚠ 2001, volume/pages unverified): the Black-empowerment counterpart. Black political incorporation raises Black participation — which means percent Black is simultaneously a threat measure for whites and an empowerment measure for Black respondents, with opposite predicted signs. If you pool races, you are averaging over two theories.

### 3.4 The gap

Putting §3.1–3.3 together: there is a literature on **context → white presidential vote for Obama** (thin: essentially Donovan, Teigen et al., Stephens-Davidowitz, Highton). There is a very large literature on **racial predispositions → white presidential vote for Obama** (Tesler and Sears and successors). There is a literature on **context → racial attitudes** (Glaser through Zingher and Thomas). What I could not find is a published test of **context × predispositions → presidential vote choice.**

The nearest analogues are instructive, and two of them point in inconvenient directions:

- **Kinder and Mendelberg (1995)**, *JOP* 57(2): 402–424, "Cracks in American Apartheid": **racial isolation enhances the impact of prejudice on racial policy opinion.** Note carefully: *isolation*, i.e. **low** percent Black, amplifies the effect of prejudice. A naive threat-activation hypothesis predicts the opposite. You need a theory that reconciles these, or a reason to expect the sign to flip when the outcome is vote choice for a Black candidate rather than policy opinion.
- **Baybeck (2006)**: context effects on attitudes appear **only in a subgroup defined by economic vulnerability** — a moderation result, but the moderator is material interest, not racial predisposition.
- **Newman, Shah, and Collingwood (2018)**, *POQ* 82(1): 122–134, "Race, Place, and Building a Base": residents of high-Latino-growth areas supported Trump more **only after** his inflammatory comments — local context × national rhetorical salience, with latent sentiment as the thing being activated. This is the closest structural template for the argument you want to make, transposed to Latino growth and Trump.
- **Schaffner (2011)**: the individual-level version of your interaction (salience × racial conservatism).

**Read this gap carefully.** A clean gap in a 75-year-old literature with abundant data is more often a graveyard than an opportunity. My honest prior is that people have run percent Black × racial resentment on ANES/CCES Obama-vote models and found unstable or null interactions, and that those results sit in file drawers. That is a reason to design for informative nulls, not a reason to avoid the question.

---

## 4. 2024 and Harris: what actually exists

Much less than you might hope, and almost none of it contextual.

- **Knuckey and Kim (2024)**, *Social Science Quarterly* 105(4): 1266–1279, "Racial resentment, sexism, and evaluations of Kamala Harris in the 2020 U.S. presidential election": racial resentment, modern sexism, and traditional sexism all affected Harris evaluations net of party ID and ideology — **but the effects did not differ considerably from those found for Biden, Obama, and Clinton.** This is the field's current best null-ish benchmark and, as noted, the biggest threat to a candidate-race-centered design.
- **Riley and Peterson**, "Beyond Glass Ceilings: Examining the Role of Racial Resentment, FIRE, and Hostile Sexism in Whites' Evaluations of Vice President Kamala Harris" (SSRN 4695984; ⚠ I could not confirm whether this has appeared in a peer-reviewed venue — check before citing as published). Some FIRE dimensions predict Harris evaluations, but **racial resentment remains the major determinant across generations.** This is the only work I found that puts racial resentment and FIRE side by side on a Harris outcome, which makes it your immediate predecessor on the measurement question.
- **Robertson (2025)**, "Paternalistic Push & Pull: The Role of Sexism in Public Opinion of Kamala Harris," *Journal of Race, Ethnicity, and Politics*. ⚠ author from an indexed record.
- **Brown, Aikawa, Pietri, Ito, and Yildirim (2026)**, "The impact of Kamala Harris's social identities during the 2024 presidential election," *PLOS ONE*: identity-salience experiments; making race salient lowered favorability regardless of political orientation, and **her Black identity, not her South Asian or combined identity, drove the effect.** ⚠ author list from an indexed record.
- ***Ethnic and Racial Studies* 48(15) (2025)**, special issue: "The 2024 U.S. Presidential Election & the Politics of Race." Interpretive/qualitative rather than quantitative, but useful for framing and for the "arc from Obama to Trump" literature.
- **Intersectional foundations you will need**: Philpot and Walton, "One of Our Own: Black Female Candidates and the Voters Who Support Them" (2007); "Melanin and Curls: Evaluation of Black Women Candidates," *JREP*; "Ladies' Choice: Intersectional Linked Fate and Public Opinion Toward Women of Color in Politics," *POQ* 89(2) (2025); "Race, Gender, and Public Opinion Toward Black Female Political Elites," *JOP* (forthcoming/online). ⚠ authorship unverified for several of these.
- **Descriptive 2024 benchmarks**: Pew's validated-voter study ("Behind Trump's 2024 Victory, a More Racially and Ethnically Diverse Voter Coalition," June 2025) and Catalist's *What Happened in 2024*. Trump's share rose among Hispanic (36%→48%), Asian (30%→40%), and Black (8%→15%) voters, with Pew attributing much of the shift to differential turnout composition rather than persuasion.

**What is missing for 2024, and it is a lot:** no published contextual analysis of the 2024 presidential vote using percent Black or any other racial-context measure that I could find; no published racial-threat framing of 2024; no test of whether Harris's dual race-gender identity changes how context operates. **If you want first-mover advantage, it is here, not in 2012.**

**Two complications specific to 2024 that you should build into the design rather than discover later:**

1. **Harris is not 2008 Obama.** She entered a 107-day campaign as a sitting Vice President with an established, already-racialized public image, facing an opponent whose entire political identity is racially structured. The "novel Black candidate activates dormant racial predispositions" mechanism that plausibly operated in 2008 has no clean analogue in 2024.
2. **The 2024 racial realignment runs the wrong way for a simple threat story.** Trump gained among Black and Latino voters. Any argument that percent Black indexes white threat response must confront the fact that the composition of the two coalitions shifted along racial lines in a direction that a pure white-threat model does not predict.

---

## 5. The major issues

These are ordered by how much damage they can do to the project.

### Issue 1 — Percent Black is a bundled proxy, not a measure of threat

Local percent Black simultaneously indexes: perceived competitive threat; opportunity for intergroup contact; historical settlement and slavery patterns; contemporary segregation; local party-system structure; local economic structure; and the local Black electorate's own political weight. **These have different and sometimes opposite predicted effects on the same dependent variable.** A significant coefficient does not identify the mechanism, and the field knows it. Anticipate this in the design (mediators, mechanism-specific measures, or a design that varies one component while holding others fixed) rather than in the limitations section.

### Issue 2 — Geographic context may be the weakest of the three contexts

**Anoll, Davenport, and Lienesch, "Racial Context(s) in American Political Behavior," *APSR***, show that geographic, social, and psychological racial contexts are **cross-cutting rather than nested**, and that **social and psychological contexts have more political influence than geographic context.** Inferring from one level to another produces incomplete or inaccurate conclusions. (APSA Race and Ethnic Politics Section Best Paper, 2022.)

This is the paper most likely to be the first thing a reviewer cites against a purely geographic design. **Read it before you write the theory section.** The constructive response is to measure more than one context — e.g., geographic percent Black plus a social-network racial composition item plus a perceived-context item — and treat their divergence as substance rather than noise.

### Issue 3 — Scale, boundaries, and perception

- **Wong, Bowers, Williams, and Simmons (2012)**, *JOP* 74(4), "Bringing the Person Back In": census units do not correspond to the contexts in people's heads; a map-drawing measure reveals that perceived contexts resemble neither the shape nor the content of administrative units. Their follow-on work ("Maps in People's Heads," *PSRM*) develops the measure further.
- **Wong (2007)**, *POQ* 71(3): 392–412, "'Little' and 'Big' Pictures in Our Heads: Race, Local Context, and Innumeracy About Racial Groups": respondents systematically overestimate minority shares. Recent PNAS work (2022; 2025) grounds this in general cognitive biases about small categories.
- **Moore and Reeves (2020)**, *PSRM* 8(4): 780–794, "Defining racial and ethnic context with geolocation data": 2.6 million GPS records from 400+ individuals; **low-level static measures systematically overstate how extreme individuals' racial contexts are.**
- **Zingher and Thomas (2014)**: results depend on both the unit chosen and the within-unit distribution.

Combined implication: **your context measure has substantial, non-classical measurement error whose magnitude depends on the unit you pick.** For an *interaction* this is worse than for a main effect, because measurement error in one interacted variable attenuates the interaction toward zero and can bias the constituent main effects in either direction. Plan multi-scale sensitivity analysis from the start, and consider including a perceived-context item.

### Issue 4 — The historical-legacy confound

**Acharya, Blackwell, and Sen (2016)**, *JOP* 78(3): 621–641, "The Political Legacy of American Slavery": southern whites in counties with high 1860 slave shares are today more Republican, more opposed to affirmative action, more racially resentful, and colder toward Black Americans — and the authors state explicitly that **the results cannot be explained by contemporary racial threat**, proposing instead behavioral path dependence.

In the South, 1860 slave share and 2020 percent Black are highly correlated. **A southern percent-Black coefficient is therefore partly a slavery-legacy coefficient**, and you will be asked to separate them. Options: control for 1860 slave share directly (their replication data is public); estimate separately in and out of the South; or use within-county change rather than levels. See also "Historical Legacies and the Racial Foundations of Government Trust in the South," *Race and Social Problems* (2026).

### Issue 5 — The moderator measurement problem

**Racial resentment.** The principled-conservatism critique is decades old and still live: Carmines, Sniderman, and Easter (2011, *ANNALS*), "On the Meaning, Measurement, and Implications of Racial Resentment"; Feldman and Huddy (2005, *AJPS*), "Racial Resentment and White Opposition to Race-Conscious Programs: Principles or Prejudice?" The best recent adjudication I found is **Agadjanian (2019/2021)**, "A Matter of Principle? On the Relationship Between Racial Resentment and Ideology," *Political Behavior*: differential item functioning tests using 1992, 2004, and 2016 ANES find that *some* items are affected by ideology, but overall **little support for the principled-conservatism thesis.** Also relevant: "Racial Resentment, Prejudice, and Discrimination," *JOP* 83(4); "The Dynamics of Racial Resentment across the 50 US States," *Perspectives on Politics*; and Cramer (2020), "Understanding the Role of Racism in Contemporary US Public Opinion," *Annual Review of Political Science* 23: 153–169.

**FIRE.** Two DeSante and Smith pieces, both 2020, and you need both:
- **DeSante and Smith (2020)**, *PS: Political Science & Politics* 53(4): 639–645, "Fear, Institutionalized Racism, and Empathy: The Underlying Dimensions of Whites' Racial Attitudes" — the measure paper.
- **DeSante and Smith (2020)**, *JOP* 82(3): 967–980, "Less Is More: A Cross-Generational Analysis of the Nature and Role of Racial Attitudes in the Twenty-First Century" — the substantive argument that racial resentment does not travel across cohorts, that younger whites score lower on racial resentment but show *stronger marginal effects* of racial animus on prejudice and policy opinion, and that FIRE outperformed racial resentment in predicting 2016 vote choice.
- Book-length: *Racial Stasis: The Millennial Generation and the Stagnation of Racial Attitudes in American Politics*, Chicago.

Note the **cohort-heterogeneity implication**: if the racial-resentment scale functions differently by cohort, then any interaction estimated on a pooled sample is an average over heterogeneous item functioning. That is an argument for including FIRE, and also an argument for cohort-stratified estimation.

I found **no published critique or failed replication of FIRE specifically** — which given the measure's youth means either that it is holding up or that it has not been stress-tested. A broader psychometric audit ("Evaluating validity properties of 25 race-related scales," *Behavior Research Methods*, 2022) reports that many race-related scales show adequate internal reliability but poor model fit and floor/ceiling effects; worth checking whether FIRE is in that set.

### Issue 6 — Cross-election comparability: FIRE did not exist in 2012

This is a hard constraint, not a nuisance. FIRE was published in 2020. **You cannot measure FIRE in 2012** unless a retrospective battery exists somewhere I did not find. Options, in descending order of defensibility:

1. **Racial resentment for both elections; FIRE for 2024 only**, framed as a two-part paper: a comparable-over-time core plus a 2024 measurement extension.
2. **Construct a partial FIRE proxy from 2012 items** and demonstrate its equivalence — likely to fail, and reviewers will treat a homemade proxy skeptically.
3. **Drop the cross-election FIRE comparison** and make the 2024 FIRE analysis the paper's novelty.

Related: even racial resentment is not obviously comparable across 2012 and 2024, given documented shifts in the meaning and distribution of the items. Test for measurement invariance across waves; do not assume it.

### Issue 7 — Candidate race versus racialized partisanship: the identification crux

Restating because it is the crux. Since the Obama era, partisanship itself has been racialized (Tesler and Sears; Sides, Tesler, and Vavreck, *Identity Crisis*, Princeton 2018 — racial attitudes the strongest predictor of white partisan change during Obama's presidency). Knuckey and Kim's Harris result — effects "not considerably different" from Biden, Obama, and Clinton — is precisely what racialized partisanship predicts.

**Consequence:** a finding that percent Black × racial resentment predicts the 2012 and 2024 vote is *not* evidence about Black candidates unless you show the interaction is different in elections without a Black candidate. **Build 2016 and 2020 (and ideally 2004) into the design as comparison elections.** The estimand you want is a difference-in-differences in the interaction — how the context × predisposition interaction changes when the Democratic nominee is Black — not the interaction itself.

This single design choice is, in my judgment, the difference between a publishable paper and a paper that gets rejected for not identifying what it claims to identify.

### Issue 8 — Sign heterogeneity, and the possibility that the sign has flipped

**Mikkelborg (2025)**, "White Democrats' Growing Support for Black Politicians in the Era of the 'Great Awokening,'" *APSR*: white Democrats' racial attitudes have liberalized markedly; support for Black candidate profiles tracks low racial resentment and, more strongly, perceptions of anti-Black discrimination; includes a meta-analysis of 42 candidate experiments. See also "As Racial Attitudes Go, So Goes Approval: Why White Democrats Favor Representatives of Color," *Political Behavior* (2025).

If white Democrats now *prefer* Black candidates while white Republicans move the other way, then the context × predisposition interaction may be **opposite in sign across partisan subgroups**, and a pooled estimate could be near zero while both subgroup effects are large. Teigen, Shaw, and McKee's density result is a second version of the same warning: opposite signs in rural versus urban high-minority settings. **Pre-specify subgroup heterogeneity (party, region, density, cohort) as a hypothesis, not a robustness check.**

### Issue 9 — Statistical power and inference on a cross-level interaction

You are proposing a cross-level interaction between a coarsely measured, spatially clustered, endogenous level-2 variable and a level-1 attitude scale. Practical implications:

- Interactions need substantially larger samples than main effects for equivalent power. ANES alone will likely not be adequate for a well-powered cross-level interaction with subgroup heterogeneity. CES/CCES (~60k) is the realistic vehicle for vote choice; ANES for measurement richness.
- Cluster-robust or multilevel standard errors at the geographic unit are mandatory, and the effective number of level-2 clusters — not the number of respondents — governs your precision on the contextual term.
- The measurement error in Issue 3 attenuates the interaction. Report what magnitude of true interaction you could detect.
- Pre-register the interaction, the unit of analysis, and the subgroup cuts. In a literature this specification-sensitive, a pre-registered null is a contribution; an unregistered positive finding will be read as a garden-of-forking-paths result. Consider a multiverse/specification-curve analysis over units (tract/ZIP/county/CD/state), context operationalizations (level, change, segregation-adjusted, proximity), and control sets — this literature is *unusually* well suited to that presentation, and it directly answers Voss and Cho-and-Baer.

### Issue 10 — Choose the dependent variable deliberately

Vote choice, turnout, and vote switching are three different outcomes with three different literatures (Krupnikov and Piston; Enos 2016; Reny, Collingwood, and Valenzuela 2019, *POQ* 83(1): 91–113; "Dynamic Racial Attitudes and Presidential Vote Switching," *JREP*). **Do all three if the data permit**; at minimum, justify the choice against Krupnikov and Piston's abstention mechanism.

---

## 6. Where I think the genuine openings are

Ranked by my estimate of contribution-per-unit-risk.

**A. The 2024/Harris contextual analysis — first-mover, high value.** Nobody appears to have published a racial-context analysis of the 2024 presidential vote. Combining that with Harris's dual race-gender identity gives you a genuinely new question: **does local racial context moderate the effect of gendered racial attitudes, and does it do so differently than it moderates racial resentment alone?** The intersectional-evaluations literature (Robertson; Riley and Peterson; Brown et al.) is entirely individual-level; adding context is a real extension rather than a replication.

**B. The measurement horse race under context.** Does the FIRE structure — particularly the institutional-racism-denial and empathy dimensions — interact with local racial context differently than racial resentment does? A plausible, theoretically motivated prediction: *denial of institutional racism* should be more context-sensitive than *resentment of perceived special favors*, because the former makes a factual claim about the local racial order that local demographics bear on. This would be a real contribution to the DeSante–Smith agenda and would justify the FIRE component independently of the threat question.

**C. The candidate-race difference-in-differences.** 2004 / 2008 / 2012 / 2016 / 2020 / 2024 gives you four white-nominee elections and (arguably) three Black-nominee elections. Estimating how the context × predisposition interaction *shifts* with nominee race is the design that actually answers your question and simultaneously answers Issue 7. This is the most defensible framing and the one I would lead with.

**D. Decomposing the channel.** Whether contextual threat operates on white choice, white turnout, or Black counter-mobilization — and whether the net partisan effect of percent Black is even signed the way threat theory predicts once Black turnout is in the model. Enos 2016, Krupnikov and Piston, Zonszein and Grossman, and Bobo and Gilliam all point at this and nobody has assembled it for presidential elections with Black candidates.

**What I would *not* lead with:** a straight percent Black × racial resentment model on the 2012 Obama vote. Donovan and Teigen et al. have the main effect; the interaction is likely underpowered and heavily confounded; and Voss's ghost is waiting.

---

## 7. Concrete design recommendations

1. **Measure context at three or more scales and report a specification curve.** Tract, ZIP, county, CD. Pre-register the primary and treat the rest as the multiverse.
2. **Do not use percent Black alone.** Follow Enos's three-part specification: size, proximity, segregation. Zingher and Thomas show that omitting segregation is an omitted-variable problem, not a refinement.
3. **Include both level and change.** Hopkins, Newman et al., and Thompson and McCabe all suggest change is the more active ingredient, especially interacted with national salience — and 2012 and 2024 differ enormously in national racial salience, which is itself a testable proposition.
4. **Add at least one non-geographic context measure** — perceived local racial composition, or social-network racial composition — in response to Anoll, Davenport, and Lienesch. If you can only do this in 2024, do it in 2024.
5. **Control for or stratify on 1860 slave share in the South** (Acharya, Blackwell, and Sen replication data is public).
6. **Build in non-Black-candidate comparison elections.** Non-negotiable, per Issue 7.
7. **Pre-specify subgroup heterogeneity**: party, region, density (per Teigen et al.), cohort (per DeSante and Smith).
8. **Test measurement invariance** of racial resentment across 2012 and 2024 before comparing coefficients.
9. **Consider the ANES 2016–2020–2024 panel.** ANES advertises a first-ever eight-year panel spanning the 2016, 2020, and 2024 cycles. A within-person design on the Harris side — same respondent, changing candidate race, potentially changing residence — is a materially stronger identification strategy than pooled cross-sections. ⚠ Verify the panel's size, geographic identifiers, and whether contextual merges require restricted-use access.
10. **Consider a movers design.** Respondents who change residence between waves give you within-person variation in context. Small N, but it directly addresses selection, which is the standing objection to all cross-sectional context work.
11. **Use Stephens-Davidowitz-style area-level animus as a competing contextual measure.** If area-level racial animus predicts the vote and percent Black does not once animus is included, that is an important and publishable finding about what percent Black has been proxying all along.
12. **Pre-register, and plan to publish the null.** Given Issues 3, 8, and 9, a well-powered pre-registered null on the interaction is a genuine contribution to a literature that has been chasing this coefficient since 1949.

---

## 8. Data options

| Source | Strengths | Limits for this project |
|---|---|---|
| **ANES 2012, 2024 time series; 2016–2020–2024 panel** | Gold-standard racial attitudes; panel allows within-person designs; 2024 fielded FIRE-era content | N too small for well-powered cross-level interactions with subgroups; fine-grained geography typically restricted-use; FIRE availability needs confirming |
| **CES/CCES 2012, 2024** | ~60k N; ZIP-level geography; validated vote; the vehicle Teigen et al. used | Limited attitude batteries; no FIRE; racial resentment items may be abbreviated |
| **Aggregate returns + census, county/precinct** | Full population; no self-report bias; supports change designs | No individual attitudes — cannot test the interaction at all without MRP or ecological assumptions |
| **MRP on CES (per Kuriwaki et al. 2024, *APSR* 118(2): 922–939)** | District-level racially polarized voting estimates with proper uncertainty | Estimates, not observations; interaction inference through MRP is delicate |
| **Original survey with geocoding** | You control the battery: FIRE, racial resentment, white identity, perceived context, map-based context | Cost; and 2012 is unrecoverable this way |
| **Nationscape / Catalist / Pew validated voter** | Scale; validated turnout | Attitude batteries thin or proprietary |

---

## 9. Core reading list

**Read first (five):**
1. Anoll, Davenport, and Lienesch, "Racial Context(s) in American Political Behavior," *APSR* — will shape your theory section whether you like it or not.
2. Teigen, Shaw, and McKee (2017), *Research & Politics* 4(2) — closest existing design to yours.
3. Donovan (2010), *PRQ* 63(4) — closest existing finding.
4. Voss (1996), *JOP* 58(4) — the critique you must pre-empt.
5. DeSante and Smith (2020), *JOP* 82(3) and *PS* 53(4) — the FIRE pair.

**Theory and classic tests:** Key (1949); Blalock (1967); Giles and Buckner (1993, *JOP* 55[3]); Giles and Hertz (1994, *APSR* 88[2]); Voss (1996); Glaser (1994, *JOP* 56[1]); Kinder and Mendelberg (1995, *JOP* 57[2]); Taylor (1998, *ASR* 63[4]); Oliver and Mendelberg (2000, *AJPS* 44[3]).

**Conditional and contemporary context:** Branton and Jones (2005, *AJPS* 49[2]); Baybeck (2006, *JOP* 68); Gay (2006, *AJPS* 50[4]); Hopkins (2010, *APSR* 104[1]); Cho and Baer (2011, *APR*); Zingher and Thomas (2014, *SSQ* 95[4]); Newman, Shah, and Collingwood (2018, *POQ* 82[1]); Anoll, Davenport, and Lienesch (*APSR*); Thompson and McCabe (2025, *PNAS*).

**Causal identification:** Enos (2014, *PNAS* 111[10]); Enos (2016, *AJPS* 60[1]); Enos (2017, *The Space Between Us*); Zonszein and Grossman (2024, *APSR* 118[3]); Acharya, Blackwell, and Sen (2016, *JOP* 78[3]).

**Measuring context:** Wong (2007, *POQ* 71[3]); Wong, Bowers, Williams, and Simmons (2012, *JOP* 74[4]); Moore and Reeves (2020, *PSRM* 8[4]); Kuriwaki, Ansolabehere, Dagonel, and Yamauchi (2024, *APSR* 118[2]).

**Racial predispositions and their measurement:** Kinder and Sanders, *Divided by Color* (1996); Feldman and Huddy (2005, *AJPS*); Carmines, Sniderman, and Easter (2011, *ANNALS*); Agadjanian (*Political Behavior*); DeSante and Smith (2020, *PS* and *JOP*); Jardina, *White Identity Politics* (2019); Cramer (2020, *ARPS* 23).

**Black candidates and presidential elections:** Tesler and Sears (2010); Tesler, "Return of Old-Fashioned Racism" (*JOP*); Schaffner (2011, *Political Psychology* 32[6]); Highton (2011, *PS*); Segura and Valenzuela (2010, *PSQ* 40[3]); Knuckey and Kim (2015, *SSQ* 96[4]); Krupnikov and Piston (2015, *Political Behavior* 37[2]); Stephens-Davidowitz (2014, *JPubE* 118); Hopkins (2009, *JOP* 71[3]); Karpowitz, King-Meadows, Monson, and Pope (2021, *JOP* 83[1]); Mikkelborg (2025, *APSR*).

**Harris, gender, and 2024:** Knuckey and Kim (2024, *SSQ* 105[4]); Riley and Peterson (SSRN 4695984); Robertson (2025, *JREP*); Brown et al. (2026, *PLOS ONE*); Philpot and Walton (2007); "Ladies' Choice" (*POQ* 89[2], 2025); *Ethnic and Racial Studies* 48(15) (2025); Pew validated-voter report (2025); Catalist, *What Happened in 2024*.

**Broader backdrop:** Sides, Tesler, and Vavreck, *Identity Crisis* (2018); Abrajano and Hajnal, *White Backlash* (2015); Craig and Richeson (2014, *Psychological Science* 25[6]); Reny, Collingwood, and Valenzuela (2019, *POQ* 83[1]).

---

## 10. Questions for you

1. **Is the paper about racial threat, or about the conditions under which racial predispositions get activated?** These lead to different designs. The second is better supported by the literature and better protected against Issue 1.
2. **How committed are you to percent Black specifically**, as opposed to a size/proximity/segregation composite or a change measure? I would push hard toward the latter.
3. **Do you have, or can you field, a survey with FIRE and geocoding?** If the 2024 arm is an original instrument, opening B becomes much stronger, and you could add perceived-context and map-based measures to answer Anoll et al.
4. **Are you willing to add 2016 and 2020 as comparison elections?** My view is that the project's central claim is not identified without them.
5. **Are Black and Latino respondents in scope, or is this a white-respondents paper?** Percent Black means opposite things for white and Black respondents (threat vs. empowerment), and Teigen et al. find essentially no contextual effect for Black voters.
6. **Turnout in scope?** Krupnikov and Piston's abstention mechanism means a choice-only design may understate the total effect of prejudice.
7. **Do you want the criminology racial-threat literature folded in?** It is large and shares the theoretical ancestor but has different outcomes and conventions.
8. **Region:** national with a South interaction, or South-focused? The slavery-legacy confound is much more severe in the South, but the South is also where the theory was born.

---

## Appendix — Search and verification notes

**Databases and channels used:** general web search over indexed scholarly records (publisher landing pages, JSTOR, Semantic Scholar records, ResearchGate, institutional repositories, and author pages). Approximately 30 targeted queries covering: foundational racial-threat theory; the Louisiana exchange; conditional-context studies; causal-identification studies; context measurement; racial-resentment and FIRE measurement; Obama-era vote-choice studies; Harris and 2024 studies; turnout and countermobilization; and intersectional candidate-evaluation work.

**Verification standard applied:** each work cited was returned by at least one search as a matching title with a publisher, repository, or journal URL. Where a query's premise was wrong, the retrieved record corrected it, and the correction is reflected above — three examples: Giles and Buckner is in *JOP*, not *AJPS*; Branton and Jones is in *AJPS*, not *JOP*; Highton (2011) appears in *PS: Political Science & Politics* rather than the venue I expected.

**Verification NOT performed, due to blocked network egress:** Semantic Scholar / OpenAlex / Crossref API existence checks; DOI resolution; full-text reading; abstract verification against the published article. **No claim in this memo rests on reading a full text.**

**Items flagged ⚠ (verify before citing):** Baybeck (2006) volume/pages; the *Electoral Studies* 2014 white-vote-decline article's authorship; the Enos (2014) *PNAS* correction's content; Gay's APSR participation article year/volume; Riley and Peterson's peer-reviewed status; Robertson (2025) authorship; Brown et al. (2026) author list; Thompson and McCabe (2025) authorship and framing; several intersectionality citations' authorship; ANES 2024 panel specifications and FIRE availability.

**Known coverage gaps in this search:** non-English literature; the criminology racial-threat tradition (deliberately excluded); working papers and dissertations beyond those surfaced incidentally; conference papers from APSA/MPSA 2025–2026, which is precisely where the earliest 2024-election contextual work is most likely to be sitting. **Before you invest, search the APSA Preprints server and recent MPSA/APSA programs for 2024-election racial-context work.** A first-mover claim on 2024 should be checked against conference programs, which my search channel does not index well.
