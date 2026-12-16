# Releases

## 1.0.0

- Sim Hours run: `01a27f5e-4d50-77e5-9208-de1243622281`, order `halden-order-1` (new_product)
- Built by: vdh-stage-loop (builder gemini:gemini-3.5-flash-lite, examiner groq:openai/gpt-oss-120b)
- Stages passed the gate: none
- Left out by the gate (the app uses the model for these): get_return_eligibility, calculate_refund_amount, requires_manual_approval, check_handoff_required, calculate_kit_partial_refund
- Built at: 2026-12-16T15:08:27Z

## 1.1.0

- Sim Hours run: `01a27f5e-4d50-77e5-9208-de1243622281`, order `halden-change-1` (change)
- Built by: vdh-stage-loop (builder gemini:gemini-3.5-flash-lite, examiner groq:openai/gpt-oss-120b)
- Built at: 2026-12-16T15:12:57Z
- Note: Change order applied to the mold only; the tested helpers in app/rules.py are unchanged. model edits: R1_HOLIDAY, R2_HOLIDAY, R10_HOLIDAY
