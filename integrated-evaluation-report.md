# Module 7 Integrated Evaluation Report: Fine-Tuning vs. Pre-Trained Inference

## 1. Comparison Table

| Task | Approach | Model | Training cost | Inference cost | Quality metric | Value |
|---|---|---|---|---|---|---|
| Sentiment classification (Lab 7A) | Fine-tuning | DistilBERT | ~30 min CPU + 3K labels | ~50 ms / example | Accuracy / Macro-F1 | 0.6234 / 0.6200 |
| Domain transfer of fine-tuned classifier (Integration 7A) | Fine-tuned model on out-of-domain text | DistilBERT | already trained | ~50 ms / example | Domain-shift judgment | Unreliable for production: neutral/negative skew and weak calibration on news |
| Extractive QA (Lab 7B) | Pre-trained inference | distilbert-base-cased-distilled-squad | 0 | ~50 ms / example | EM / token-F1 | 0.3440 / 0.4611 |
| Abstractive summarization (Integration 7B) | Pre-trained inference | sshleifer/distilbart-cnn-6-6 | 0 | ~3 sec / example | ROUGE-1 / 2 / L F1 | 0.3683 / 0.1578 / 0.2663 |

## 2. Findings

- Fine-tuning produced the strongest task-specific result on app-review sentiment, but only modestly: 0.6234 accuracy and 0.6200 macro-F1. Negative and positive were solid; neutral was the weak spot at 0.4669 F1.
- Domain shift hit hard. On news, the app-review classifier leaned neutral/negative, with 464 neutral, 396 negative, 173 positive, and only 0.6285 mean confidence.
- Pre-trained QA was fast and cheap, but not strong enough for blind trust: 0.3440 EM and 0.4611 token-F1.
- Summarization was useful out of the box, but fragile: ROUGE-1 / 2 / L landed at 0.3683 / 0.1578 / 0.2663, and one high-ROUGE case still changed a key fact.

## 3. Faithfulness Check

### Example A — high ROUGE

> Article excerpt: "John Mayer has bowed out of a series of concerts after suffering from 'something next to my vocal cords called a granuloma'... the condition... had prevented him from going ahead with the performances... 'Born and Raised' also will be delayed."
>
> Predicted summary: "John Mayer has suffered from a granuloma, a small area of tissue inflammation in the lungs. The singer and songwriter said he had undergone months of monitoring. His soon-to-be-released album 'Born and Raised' also will be delayed."
>
> ROUGE-1: 0.6575; ROUGE-2: 0.4507; ROUGE-L: 0.6027
>
> Faithful? No. The summary moves the granuloma from next to Mayer's vocal cords to his lungs. ROUGE loved the overlap and missed the medical-location error.

### Example B — mid ROUGE

> Article excerpt: "Sasha and Malia Obama had front row seats for Monday night's Kids' Inaugural Concert... Miley Cyrus, Demi Lovato, Bow Wow, the Jonas Brothers and others performed... Michelle Obama... called on the young people to play a part in their country's future now."
>
> Predicted summary: "Michelle Obama calls on young people to play a part in their country's future now. Thousands of kids danced and yelled in Washington's Verizon Center. Miley Cyrus, Demi Lovato, Bow Wow, the Jonas Brothers and others performed. Michelle Obama: 'Are we ready to go?'"
>
> ROUGE-1: 0.4176; ROUGE-2: 0.1798; ROUGE-L: 0.2418
>
> Faithful? Yes. It captures the core event but drops side details. ROUGE caught the missing coverage, but not the difference between harmless omission and real risk.

### Example C — low ROUGE

> Article excerpt: "Although this is a challenging market for new grads, remember: Attitude can be the key to your success... what lies ahead is an extremely challenging and competitive job market."
>
> Predicted summary: "New grads are looking for jobs near their college or hometowns. Indianapolis, Philadelphia and Cincinnati are the top cities for new grads. The list is based on the ranking of the top U.S. cities with the highest concentration of young adults."
>
> ROUGE-1: 0.1282; ROUGE-2: 0.0000; ROUGE-L: 0.0769
>
> Faithful? Yes. The low score may be driven by a mismatched or poorly aligned reference, not necessarily by an unfaithful summary. This is the sharpest warning: bad references can make a good summary look bad.

## 4. Production Decision Matrix

| Scenario | Recommendation | Justification |
|---|---|---|
| Real-time app-review sentiment dashboard for a trading desk | Fine-tuning | Use the fine-tuned model only as a decision-support signal, not an automated trading trigger, because 0.6200 macro-F1 is too weak for direct financial action. |
| Internal tech / entertainment news summary digest for a newsroom team | Pre-trained inference | Use pre-trained summarization for draft digests because it costs no training data, but keep editors in the loop after 0.3683 / 0.1578 / 0.2663 ROUGE and the faithfulness miss. |
| Domain-expert QA on legal contracts | Fine-tuning | Fine-tune because generic QA only reached 0.3440 EM and 0.4611 F1 on easier tech-news QA, far below the bar for legal work. |

## 5. What You Would Do Differently

With labeled tech and entertainment summaries, I would fine-tune the summarizer and build a small factuality audit set beside ROUGE. The target is not prettier summaries; it is fewer dangerous compressions, like the John Mayer example where a high-overlap summary moved a medical condition to the wrong place.

## 6. Limits of the Evaluation

The biggest limit is simple: the metrics are not the product risk. ROUGE missed a serious faithfulness error and punished a likely reference mismatch; EM and token-F1 do not measure confidence or abstention. The latency numbers are also single-request estimates, not load tests, so they compare models but do not certify production readiness.
