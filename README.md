# Public Interest Technology for Sovereign AI

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25074976.svg)](https://doi.org/10.5281/zenodo.25074976)

A free teaching module for one 90-minute undergraduate class in any discipline, released under CC BY 4.0. Students use a generative AI tool to summarize a fictional child protection case file, check every sentence against the record, find what the summary leaves out and write a corrected version. No programming is needed, and a graduate student instructor or teaching assistant can teach the session from these materials with about an hour of preparation.

You are welcome to teach it as it is, adapt it for your course and share what you make.

## Why this module

Canada is investing in sovereign compute, which settles where AI systems run and who owns the hardware. AI is already widespread in Canadian public services, from the more than 400 systems in the Government of Canada's AI Register, of which Microsoft is the largest single supplier, to visa triage, child welfare casework and homelessness services. Running a model on Canadian hardware does not make its output accurate. The module teaches students to check what a model writes into a public record and to identify who is accountable for it. For instructors, it is a complete, ready-to-teach session that adds AI literacy to an existing course in a single class, with an in-class exit ticket that shows what students can do. It builds on the textbook *Human-Centered Data Science: An Introduction* (MIT Press, 2022) and follows the design of the [HCDS Pedagogy Toolkit](https://doi.org/10.5281/zenodo.18092859).

## What students do

1. **Activity 1.** Students compare three deployments, at a provincial agency, a city and a hospital, by asking where the model runs, who checks its output and who is accountable for it. Only the answer about hosting changes.
2. **Activity 2.** Students label each sentence of a short generated summary of a four-entry tenant file as Supported, Changed or Unsupported and name an omission.
3. **Activity 3, the exit ticket.** In groups or individually, students summarize a 14-entry child protection file with the AI tool their instructor chooses, label each sentence, list omissions, write a corrected summary and state who is accountable for it. Each group submits one slide.

## Learning outcomes

On completion of the module, students will be able to

1. explain why control of computing infrastructure does not determine who is accountable for what a generative AI system writes into a public record;
2. check a generated summary against its source record and label each sentence Supported, Changed or Unsupported, citing the entries used;
3. identify omissions that would change the decision a summary is meant to inform;
4. describe a record of the check that another person could audit.

## Teach this module

- **Start here.** Read the [instructor notes](instructor-notes/pit-sovereign-ai_instructor-notes.pdf), then the [slides](slides/pit-sovereign-ai_slides.pdf). The notes contain the timed run sheet, preparation steps, guidance during class and the answer keys.
- **Download.** Get the latest release from [Zenodo](https://doi.org/10.5281/zenodo.25074976) or this repository's Releases page, or use the green Code button to download everything as a zip.
- **Time.** One 90-minute class. The notes include 50-minute and two-hour versions.
- **AI tool.** Any generative AI chat tool that accepts pasted text will work. The host instructor chooses the tool and agrees to its use in the session. The materials use Microsoft Copilot Chat as the example, and classes without a tool work from the example summary in the exit ticket sheet.
- **Before class.** Post the [exit ticket sheet](assignment/pit-sovereign-ai_group-exit-ticket.pdf), the [case file](assignment/case-file-26-0418.txt) and the [one-slide template](assignment/exit-ticket-slide-template.pptx) on the course site, and run the prompt twice in the chosen tool.
- **Room.** A projector, seating for groups of two to five, and a laptop or tablet for each group or student.

## Included materials

| Folder | Files | Description |
|---|---|---|
| `slides/` | `pit-sovereign-ai_slides.pptx`, `.pdf` | 27 slides with speaker notes, including Activities 1 to 3 |
| `instructor-notes/` | `pit-sovereign-ai_instructor-notes.docx`, `.pdf` | Timing, variations, materials, preparation, guidance during class, exit tickets, readings and keys |
| `assignment/` | `pit-sovereign-ai_group-exit-ticket.docx`, `.pdf` | The group or individual exit ticket, with the case file and an example summary as appendices |
| `assignment/` | `exit-ticket-slide-template.pptx`, `.pdf` | The one-slide template on which groups submit their work |
| `assignment/` | `case-file-26-0418.txt` | The case file as plain text, for pasting into a generative AI tool |
| `exit-quiz/` | `pit-sovereign-ai_individual-exit-ticket.docx`, `.pdf`, `.csv` | Optional individual exit ticket of five multiple-choice questions (student version and question bank) |
| `exit-quiz/` | `pit-sovereign-ai_individual-exit-ticket_qti.zip` | The same questions as a QTI 1.2 package for Canvas and Quercus |

To import the individual exit ticket into Canvas or Quercus, open the course settings, choose Import Course Content, select "QTI .zip file" and upload the package. The import should first be tested in a sandbox course. Because the key is published in the instructor notes, the exit ticket is suited to formative use.

The case file is fictional. Every person, agency and event in it was invented for this module.

## Adapt and reuse

CC BY 4.0 lets you copy, adapt and redistribute the materials, including for commercial purposes, provided you give credit. The instructor notes describe adaptations for large classes, online delivery and classes without laptops. Instructors in other fields can replace the three deployments in Activity 1 with examples from their own field, keeping the case file, prompt and labels unchanged so that results can be compared across courses. Please credit adaptations as "Adapted from Guha, *Public Interest Technology for Sovereign AI* (2026)". We would be glad to hear how you used the module, at shion.guha@utoronto.ca.

## Cite this module

Guha, S. 2026. *Public Interest Technology for Sovereign AI*. Teaching module. Faculty of Information, University of Toronto. Zenodo. https://doi.org/10.5281/zenodo.25074976

Please also cite the textbook and the toolkit on which the module draws.

Aragon, C., Guha, S., Kogan, M., Muller, M., and Neff, G. 2022. *Human-Centered Data Science: An Introduction*. MIT Press, Cambridge, MA.

Guha, S., Chui, V., Silver, M., and Irfan, M. 2025. *HCDS Pedagogy Toolkit*. Zenodo. https://doi.org/10.5281/zenodo.18092859

## Licence

The module is released under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0). Quotations from *Human-Centered Data Science* remain under the publisher's copyright, and the University of Toronto and HCDS Lab names and logos are not licensed for reuse.

## Acknowledgement

The module was developed with the support of a Generative AI Module Design Award from the Centre for Analytics and Artificial Intelligence Engineering (Carte), University of Toronto, funded by the Cognizant Generative AI Training Donation.

## Scholarly foundations

The module draws on three bodies of work. Its concepts derive from the textbook *Human-Centered Data Science: An Introduction*, principally constructed ground truth and provenance (Chapter 3) and human-AI collaboration and the chain of responsibility (Chapter 7). Its pedagogical design follows the HCDS Pedagogy Toolkit and builds on research by the author and colleagues on teaching human-centred data science in computing and information courses, including courses whose syllabi leave no room for it. The case and the argument about accountability draw on the same group's research on AI in public services. Its analysis of all 409 systems in the Government of Canada's AI Register shows how widely federal institutions use AI and identifies Microsoft as their largest single supplier. Its studies of visa triage, child welfare casework, homelessness services, policing and public universities examine AI in front-line services, and its work on the accuracy trap and the prioritization of scarce public resources shows why accuracy is a poor guide to decisions about scarce public services.

The instructor notes set out the module's pedagogical design. Responsibility for the task passes from the facilitator to the students across three activities, following the gradual release of responsibility model, and the facilitator's review of Activity 2 and the example check on slide 21 function as worked examples. Group work rests on evidence that peer discussion improves performance on conceptual questions. The exit tickets are formative assessments, and the individual exit ticket adds retrieval practice. The three sentence labels follow the distinction drawn in summarization research between intrinsic and extrinsic hallucinations, and the emphasis on checking before reliance responds to research on automation bias. A table in the instructor notes aligns each learning outcome with the slides, activities and exit ticket items that teach, practise and assess it, following the principle of constructive alignment.

### Textbook

- Aragon, C., Guha, S., Kogan, M., Muller, M., and Neff, G. 2022. *Human-Centered Data Science: An Introduction*. MIT Press, Cambridge, MA.

### Pedagogical design and research

- Guha, S., Chui, V., Silver, M., and Irfan, M. 2025. *HCDS Pedagogy Toolkit*. Zenodo. https://doi.org/10.5281/zenodo.18092859
- Chui, V., McConvey, K., Chui, D., Bernstein, M., and Guha, S. 2026. Integrating Human-Centered Data Science into Computing Education: Insights from Semi-Structured Interviews. In *Proceedings of the 57th ACM Technical Symposium on Computer Science Education V.2 (SIGCSE TS 2026)*. ACM, 1271-1272. https://doi.org/10.1145/3770761.3777231
- Chui, V., McConvey, K., Chui, D., Bernstein, M., and Guha, S. Embedded Human-Centered Data Science in a Graduate Programming Course: A Framework and Case Study. Manuscript under review.
- Chui, V., Silver, M., Irfan, M., and Guha, S. Teaching Human-Centered Data Science When There Is No Room in the Syllabus. Manuscript under review.
- Guha, S. 2026. Module 4: Fairness, Non-Discrimination, and Inclusion in AI. In *Global MOOC on the Ethics of AI*. UNESCO and LG AI Research, Coursera.

### Research on AI and algorithms in public services

- Saxena, D., Badillo-Urquiola, K., Wisniewski, P. J., and Guha, S. 2020. A Human-Centered Review of Algorithms used within the U.S. Child Welfare System. In *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems (CHI '20)*. ACM. https://doi.org/10.1145/3313831.3376229
- Saxena, D., Badillo-Urquiola, K., Wisniewski, P. J., and Guha, S. 2021. A Framework of High-Stakes Algorithmic Decision-Making for the Public Sector Developed through a Case Study of Child-Welfare. *Proceedings of the ACM on Human-Computer Interaction* 5, CSCW2, Article 348. https://doi.org/10.1145/3476089
- Saxena, D., Moon, E., Shehata, D., and Guha, S. 2022. Unpacking Invisible Work Practices, Constraints, and Latent Power Relationships in Child Welfare through Casenote Analysis. In *Proceedings of the 2022 CHI Conference on Human Factors in Computing Systems (CHI '22)*. ACM, Article 120. https://doi.org/10.1145/3491102.3517742
- Saxena, D., Moon, E. S.-Y., Chaurasia, A., Guan, Y., and Guha, S. 2023. Rethinking "Risk" in Algorithmic Systems Through A Computational Narrative Analysis of Casenotes in Child-Welfare. In *Proceedings of the 2023 CHI Conference on Human Factors in Computing Systems (CHI '23)*. ACM, Article 873. https://doi.org/10.1145/3544548.3581308
- Saxena, D. and Guha, S. 2024. Algorithmic Harms in Child Welfare: Uncertainties in Practice, Organization, and Street-level Decision-making. *ACM Journal on Responsible Computing* 1, 1, Article 2. https://doi.org/10.1145/3616473
- Haque, M. R., Saxena, D., Weathington, K., Chudzik, J., and Guha, S. 2024. Are We Asking the Right Questions?: Designing for Community Stakeholders' Interactions with AI in Policing. In *Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems (CHI '24)*. ACM. https://doi.org/10.1145/3613904.3642738
- McConvey, K. and Guha, S. 2024. "This is not a data problem": Algorithms and Power in Public Higher Education in Canada. In *Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems (CHI '24)*. ACM. https://doi.org/10.1145/3613904.3642451
- Moon, E. S.-Y. and Guha, S. 2024. A Human-Centered Review of Algorithms in Homelessness Research. In *Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems (CHI '24)*. ACM. https://doi.org/10.1145/3613904.3642392
- Moon, E. S.-Y., Saxena, D., Maharaj, T., and Guha, S. 2024. Beyond Predictive Algorithms in Child Welfare. In *Proceedings of Graphics Interface 2024*. https://doi.org/10.48550/arXiv.2403.05573
- Moon, E. S.-Y., Saxena, D., Das, D., and Guha, S. 2025. The Datafication of Care in Public Homelessness Services. In *Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems (CHI '25)*. ACM. https://doi.org/10.1145/3706598.3713232
- Moon, E. S.-Y., Tamura, M., Zhai, A., Habib, N., Shirazi, B., Kassam, A., Saxena, D., and Guha, S. 2026. The Promises and Perils of using LLMs for Effective Public Services. In *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems (CHI '26)*. ACM. https://doi.org/10.1145/3772318.3790297
- Das, D., Tessono, C., Ahmed, S. I., and Guha, S. 2026. Bureaucratic Silences: What the Canadian AI Register Reveals, Omits, and Obscures. In *Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency (FAccT '26)*. ACM. https://doi.org/10.1145/3805689.3812336
- Das, D., Tamura, M., Ahmed, S. I., and Guha, S. 2026. "Is This Not Enough?": Asymmetries in Institutional Accountability and Collective Sensemaking in the Case of Canada's Algorithmic Visa Triage System. In *Proceedings of the ACM SIGCAS/SIGCHI Conference on Computing and Sustainable Societies (COMPASS '26)*. ACM. https://doi.org/10.1145/3811242.3819106
- Moon, E. S.-Y. and Guha, S. 2026. The Paradox of Prioritization in Public Sector Algorithms. In *Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency (FAccT '26)*. ACM. https://doi.org/10.1145/3805689.3812293
- Moon, E. S.-Y., Tamura, M., and Guha, S. 2027. The Accuracy Trap: Structural Scarcity Amplifies Relative Inequality in Algorithmic Allocation. In *Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-27)*. AAAI Press. To appear. https://arxiv.org/abs/2608.11491
- Saxena, D., Badillo-Urquiola, K., Wisniewski, P., and Guha, S. 2025. *ADMAPS Lifecycle Checklist (v1)*. Zenodo. https://doi.org/10.5281/zenodo.18077990
- Kommiya Mothilal, R., Zhang, S., Ahmed, S. I., and Guha, S. 2026. *Reasoning about Reasoning (RaR): A Worksheet for Reflective Use of LLM Reasoning in HCI*. Zenodo. https://doi.org/10.5281/zenodo.18653842

### Policy context and other sources

- Prime Minister of Canada. 2026. Prime Minister Carney launches AI for All: Canada's new national artificial intelligence strategy. News release, June 4, 2026. https://www.pm.gc.ca/en/news/news-releases/2026/06/04/prime-minister-carney-launches-ai-all-canadas-new-national-artificial
- Innovation, Science and Economic Development Canada. 2026. Canada's National Artificial Intelligence Strategy: AI for All. https://ised-isde.canada.ca/site/ised/en/canadas-national-artificial-intelligence-strategy-ai-all
- Innovation, Science and Economic Development Canada. 2026. AI Sovereign Compute Infrastructure Program. https://ised-isde.canada.ca/site/ised/en/ai-sovereign-compute-infrastructure-program
- Innovation, Science and Economic Development Canada. 2026. Enabling Large-Scale Sovereign AI Data Centres. https://ised-isde.canada.ca/site/ised/en/enabling-large-scale-sovereign-ai-data-centres
- Mackinlay, J. 1986. Automating the Design of Graphical Presentations of Relational Information. *ACM Transactions on Graphics* 5, 2, 110-141. https://doi.org/10.1145/22949.22950

### Learning, assessment and AI literacy

- Atkinson, R. K., Derry, S. J., Renkl, A., and Wortham, D. 2000. Learning from Examples: Instructional Principles from the Worked Examples Research. *Review of Educational Research* 70, 2, 181-214. https://doi.org/10.3102/00346543070002181
- Biggs, J. 1996. Enhancing Teaching through Constructive Alignment. *Higher Education* 32, 3, 347-364. https://doi.org/10.1007/BF00138871
- Black, P. and Wiliam, D. 1998. Assessment and Classroom Learning. *Assessment in Education: Principles, Policy & Practice* 5, 1, 7-74. https://doi.org/10.1080/0969595980050102
- Long, D. and Magerko, B. 2020. What is AI Literacy? Competencies and Design Considerations. In *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems (CHI '20)*. ACM, 1-16. https://doi.org/10.1145/3313831.3376727
- Maynez, J., Narayan, S., Bohnet, B., and McDonald, R. 2020. On Faithfulness and Factuality in Abstractive Summarization. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics*. ACL, 1906-1919. https://doi.org/10.18653/v1/2020.acl-main.173
- Parasuraman, R. and Manzey, D. H. 2010. Complacency and Bias in Human Use of Automation: An Attentional Integration. *Human Factors* 52, 3, 381-410. https://doi.org/10.1177/0018720810376055
- Pearson, P. D. and Gallagher, M. C. 1983. The Instruction of Reading Comprehension. *Contemporary Educational Psychology* 8, 3, 317-344. https://doi.org/10.1016/0361-476X(83)90019-X
- Roediger, H. L., III and Karpicke, J. D. 2006. Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention. *Psychological Science* 17, 3, 249-255. https://doi.org/10.1111/j.1467-9280.2006.01693.x
- Smith, M. K., Wood, W. B., Adams, W. K., Wieman, C., Knight, J. K., Guild, N., and Su, T. T. 2009. Why Peer Discussion Improves Student Performance on In-Class Concept Questions. *Science* 323, 5910, 122-124. https://doi.org/10.1126/science.1165919
- Wiggins, G. 1990. The Case for Authentic Assessment. ERIC Digest ED328611. ERIC Clearinghouse on Tests, Measurement, and Evaluation, Washington, DC.

### University of Toronto guidance

- Office of the Vice-Provost, Teaching and Learning, University of Toronto. 2024. Generative Artificial Intelligence in the Classroom: FAQ's. https://viceprovostundergrad.utoronto.ca/?p=19012
- Centre for Teaching Support & Innovation, University of Toronto. 2026. Microsoft Copilot Chat. https://teaching.utoronto.ca/tool-guides/microsoft-copilot/
- University of Toronto. 2026. AI Kitchen. https://ai.utoronto.ca/tools-and-training/ai-kitchen/
