these are examples where predicted = 1 but actual = 0. most of these are marketing/pseudo-marketing mails, so we are going to curate our dataset again to make sure mismatch examples are effectively labeled for our dataset.

# Keyword ideas

## Keywords to remove FPs from training

```
drop_threshold = 4 & 1500 

;patterns to drop examples from fraud label
best_regards = (?^|^\s+|^>)(?: |)Best Regards
sincerely = (?^|^\s+|^>)(?: |)Sincerely
regards = (?^|^\s+|^>)(?: |)Regards
your_sincerely = (?^|^\s+|^>)(?: |)Your Sincerely
yours_sincerely = (?^|^\s+|^>)(?: |)Yours Sincerely
yours_truly = (?^|^\s+|^>)(?: |)Yours Truly
yours_faithfully = (?^|^\s+|^>)(?: |)Yours Faithfully
thanks = (?^|^\s+|^>)(?: |)Thanks
thank_you = (?^|^\s+|^>)(?: |)Thank You
message_id = (?^|^\s+|^>)(?: |)Message-ID:
from = (?^|^\s+|^>)(?: |)From: 
sent = (?^|^\s+|^>)(?: |)Sent:
to = (?^|^\s+|^>)(?: |)To:
cc = (?^|^\s+|^>)(?: |)Cc:
undelivery = (?^|^\s+|^>)(?: |)Undelivered Mail Returned to Sender
undeliverable = (?^|^\s+|^>)(?: |)Undeliverable:
missed_reply = (?^|^\s+|^>)(?: |)re\s

;reply patterns
replies = re\:|Re\:|RE\:|Fw\:|FW\:|Fwd\:|FWD\:|fwd\:

;marketing patterns
marketing = unsubscribe|read our Privacy Policy|update your(?: |)(?:communication|)(?: |)preferences|future(?: |)(?:promotional|)(?: |)(?:e-mail|e-mails|emails|email)|receive(?: |)(?:these notices|)(?: |)in the future|above for more information|mailing list|please click here and you will be removed|your name removed|remove yourself from this list|your (?:email|e-mail) removed|from our (?:email|e-mail) list|To be REMOVED from (?:this|our) list|To view our privacy policy|just let us know by clicking here|All prices and product availability subject to change without notice|(?:opt-out|opt out)|(?:opt in|opt-in|opted in|opted-in) to receive|if you no longer wish to receive|thank you for shopping with us|newsletter
```
