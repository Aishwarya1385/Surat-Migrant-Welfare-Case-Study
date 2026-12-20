# Improving Welfare Access for Migrant Workers in Surat

*Independent case study based on public research. This is a design proposal and has not been tested.*

## Executive summary

| | |
|---|---|
| **Problem** | Migrant workers in Surat do not use welfare schemes available to them |
| **Root causes** | Missing or incorrect documents, and the cost of a lost working day |
| **Proposal** | Employer-linked outreach with two processing tracks, plus extended-hours appointment kiosks |
| **Principle** | Technology stays with the service provider, so workers need no digital skills |
| **Key risks** | Employer resistance, night-shift workers, and workers outside the formal workforce |

## 1. Migrants face two barriers to welfare: documents and time

**Documents.** Many workers lack address proof, a Surat bank account or a ration card, and some find digital government systems hard to use.

**Time.** Most workers are paid by the piece or by the day and have no paid leave. A visit to a government office costs a day's pay, and offices are open during working hours.

## 2. The evidence

Most figures come from one survey of 150 power-loom workers in Ved Road and Amroli (Aajeevika Bureau, *Unlocking the Urban*). The sample is small and covers one industry, so the findings describe this group and should not be applied to all Surat migrants.

### Few workers hold Surat-based documents
![Documentation gap](images/01_documentation_gap.png)

Only 31% held a Surat Aadhaar. None held a ration card or a written rent agreement. Missing address proof was the main obstacle reported.

### Incomes are modest, so a lost day is costly
![Income distribution](images/02_income_distribution.png)

Most workers earn Rs.11,000-19,000 a month. Single migrants reported sending home 40-60% of income. The ILO / Aajeevika / CMID report notes there is no paid leave.

### Service hours overlap with shift hours
![Time clash](images/04_time_clash.png)

Mess-room workers run two 12-hour shifts. The same ILO report finds urban health centres hard to reach because of their timings, which pushes workers to costlier private care.

### Access to public services is low
![Service access](images/03_service_access.png)

92% use private healthcare and 31% knew of government health schemes. Of the children recorded, 30% of school-age children were not in school.

### Supporting findings from other sources

| Finding | Source |
|---|---|
| Factory, ESI and PF registrations are unreliable for identifying migrant workers | India Exclusion Report |
| For some groups the barrier is lack of a network to approach institutions, not lack of awareness | Aajeevika Bureau, research on Adivasi migrants in Surat textiles |
| Banking access under 33% in a sample of 43,000+ registered Odisha migrants | Odisha State Migration Profile |

## 3. Two interventions reduce both barriers

### Intervention 1: Employer-linked outreach (addresses documents)

1. Reach workers through factories and textile associations.
2. Screen documents with a paper (OMR) form against scheme requirements.
3. Route workers into two tracks:
   - **Complete documents:** direct to an application-processing team.
   - **Missing or incorrect documents:** to a remediation team, for example for Aadhaar corrections.
4. Counsel each worker on eligible schemes and the documents to bring.
5. In a later phase, agree bulk filing or designated submission with the Surat Municipal Corporation (SMC).

```mermaid
flowchart TD
    A[Outreach through factories and employer associations] --> B[Paper form checks documents against scheme requirements]
    B --> C{Documents complete?}
    C -- Yes --> D[Application-processing team]
    C -- No --> E[Documentation-remediation team]
    E --> D
    D --> F[Counselling on eligible schemes and documents to bring]
    F --> G[Later: bulk filing with SMC]
```

### Intervention 2: Extended-hours kiosks (addresses time)

- Kiosks in migrant-dense areas, open into the evening and possibly until midnight, staffed by men and women.
- Appointments to reduce queues.
- The outreach record is linked to the appointment, so staff know which documents are missing.
- Booking by WhatsApp chatbot for workers with internet, and by phone for those without.

## 4. The proposal builds on existing services

| Existing service | Current role | Added by this proposal |
|---|---|---|
| SMC Migrant Cell and entitlement camps | Outreach to migrants, including through industry | A standing document-based triage in place of periodic camps |
| Common Services Centres | Assisted-digital outlets run by village-level entrepreneurs | Evening hours and pre-screened visits |
| e-Shram | National worker registration | A pipeline of verified workers |
| Aadhaar / UIDAI services | Some updates online, others need physical authentication | A dedicated remediation track |
| Employer and textile associations | Possible reach channel | Company-to-company outreach |

The ILO / Aajeevika / CMID report also recommends migrant facilitation centres, so the concept is not new. The contribution is the triage step, the shared record between outreach and appointments, and hours that match shifts. The first task is to map what these services already cover in Surat.

## 5. Risks and open questions

| Issue | Why it matters | Next step |
|---|---|---|
| Night-shift workers | Evening kiosks serve day-shift workers only; night shift starts at 7pm | Test a daytime or weekend channel |
| Employer resistance | Employers may fear PF and ESI inspections | Pilot with a few willing employers |
| Workers outside the workforce | Off-book workers and long contractor chains are hard to reach through employers | Use the kiosks as the second channel |
| Home-based and worksite-resident workers | Neither channel reaches them well | Test community-based outreach |
| Cost per completed application | Decides between factory outreach and kiosks | Collect cost data in a pilot |
| Local fixability of documents | Some problems depend on home-state records | Sample cases to find the local share |

## Sources

Full references are in [`sources.md`](sources.md).

## License

CC BY 4.0.
