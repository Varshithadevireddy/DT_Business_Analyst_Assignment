Task 2: Patient Care & Communication System Design
Understanding the Problem

Doctors often get pulled into WhatsApp chaos for routine patient queries. The objective is to design a simple control system that preserves care quality while protecting the doctor’s cognitive time.

1. Classification of Patient Messages
Category A: Fully Automated

Appointment reminders

Lab report ready notifications

Medicine refill reminders

Routine follow-up reminders

Handled via automated WhatsApp/SMS.

Category B: Human-in-the-Loop (Staff Managed)

Appointment rescheduling

Non-emergency side-effect clarification

General follow-up questions

Handled by trained staff using predefined templates. Escalated only if required.

Category C: Doctor-Only

Emergency symptoms

Clinical decision-related questions

Complication reporting

Escalated selectively to the doctor.

2. Google Sheet–Based Control System
Sheet 1: Patient Master

Patient ID

Visit Date

Diagnosis

Follow-up Date

Risk Level (Low / Medium / High)

Sheet 2: Communication Queue

Patient ID

Message Type

Due Date

Status (Pending / Sent / Escalated)

Handler (Auto / Staff / Doctor)

Sheet 3: Message Templates

Appointment reminders

Follow-up messages

Lab report notifications

3. How This System Minimizes Doctor Time

Doctor does not directly handle WhatsApp messages

Only escalated, high-value cases reach the doctor

Repetitive communication is automated

Clear audit trail of patient communication is maintained

The system absorbs noise so the doctor handles only signal.

4. Optional Automation (Incremental)

Google Apps Script to trigger reminders based on follow-up dates

WhatsApp/SMS APIs (e.g., Twilio, Gupshup)

Rule-based escalation logic

Automation can be added gradually without disrupting clinic workflows.

Closing Note

This solution prioritizes early error detection, behavioral compliance, and doctor time protection over perfect reconciliation. The focus is on realistic, low-friction systems that work inside real clinics, not ideal environments.
