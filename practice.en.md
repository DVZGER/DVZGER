[← Profile](README.en.md) &nbsp; · &nbsp; [Русский](practice.md)

# Integration and validation

These examples come from separate tasks. CoachFlow runs its server endpoints in Next.js.

## FastAPI

**Document recognition · separate project**

Translators need to know whether an uploaded document is still being processed. I separated job submission from result retrieval. The Python service supports synchronous recognition and a background mode that reports progress without holding the original request open.

| Action | Response |
| --- | --- |
| Submit a background job | Job identifier and initial stages |
| Poll while it runs | HTTP 202 with the stage list |
| Poll after completion | HTTP 200 and recognition results for review |
| Request a missing job | HTTP 404. Unknown or expired job |

This implementation stores job state in process memory. Multiple independent workers would need a shared store. Tests compare results from both modes and cover intermediate status and errors.

## XML

**Receiving a work statement · training example**

A fictional statement A-17 contains a contract number, a date, a description and an amount. XML carries the values. The name “Sections A & B” needs `&amp;` for its ampersand. A bare ampersand here causes parsing to fail before the amount can be checked.

## XSD

The schema defines the required structure. The amount must be positive with at most two fractional digits. In XML the amount uses a decimal point and no thousands separator, for example `125000.00`. The table uses local display formatting. The accounting system checks the remaining contract balance.

| Example | XML parsing | XSD validation | Balance of 500,000.00 |
| --- | --- | --- | --- |
| 125,000.00 | Pass | Pass | Accept |
| Bare & in the name | Error | Skipped | Skipped |
| 0.00 | Pass | Error | Skipped |
| 500,000.01 | Pass | Pass | Exceeds balance by 0.01 |

I checked all four fictional documents locally. File authors can correct markup and field formats. An overrun calls for a review against the contract.

[Profile](README.en.md) · [CoachFlow integrations](https://github.com/DVZGER/coachflow-showcase/blob/main/README.en.md#ai-and-integrations)
