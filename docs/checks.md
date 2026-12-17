# Checks

## Full headers not preserved

Key `full_headers_preserved`, severity critical, weight 20. Forwarded or printed mail destroys routing evidence. Fix: Preserve original EML or MSG with complete headers.

## Authentication results not captured

Key `auth_results_captured`, severity critical, weight 16. SPF, DKIM and DMARC verdicts prove spoofing or its absence. Fix: Capture Authentication-Results at collection time.

## Received chain not analysed

Key `received_chain_analysed`, severity high, weight 14. Forged hops hide in an unread Received chain. Fix: Parse every hop for time, IP and inconsistency.

## Message-ID not traced

Key `message_id_traced`, severity high, weight 12. Message-ID links copies across mailboxes and logs. Fix: Trace Message-ID through gateway and mailbox logs.

## Attachments not hashed

Key `attachments_hashed`, severity high, weight 12. Unhashed attachments cannot be matched to later findings. Fix: Hash attachments at collection and verify before analysis.

## Timezone basis not documented

Key `timezone_basis_documented`, severity medium, weight 10. Header times misread by hours break the timeline. Fix: Document UTC basis and each hop offset.

## Export method not recorded

Key `mailbox_export_method_recorded`, severity medium, weight 10. Unrecorded exports cannot be defended as complete. Fix: Record tool, query and custodian for every export.

## Analyst notes not signed

Key `analyst_notes_signed`, severity low, weight 6. Unsigned notes weaken the examination record. Fix: Sign and date contemporaneous analyst notes.
