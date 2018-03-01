This article on accessibility of the checkbox feature(reCAPTCHA or no-captcha) may help with this issue:
http://simplyaccessible.com/article/googles-no-captcha/

A few competing captcha-like solutions are listed here:
https://www.w3.org/WAI/GL/wiki/Captcha_Alternatives_and_thoughts

Are you seeing the image select challenge repeatedly and unable to pass the challenges?
Are you experiencing this image select challenge more frequently on a mobile device?
Do you know of a specific alternative way to check if user is human? Other than reCAPTCHA, the next best alternatives I could find were much less friendly like scrambled images, audio... reCAPTCHA escalates to the more difficult challenges like image selection only when its AI finds the simpler challenge results too bot-like.
Unfortunately, we can't turn off the potential image selection in reCAPTCHA so we'd have to switch to a completely different human-authenticating solution to be sure no image-select challenge is ever given to a user.

For the contact feature specifically, the risk of abuse is low enough that we could stop using it and see how lucky we are without getting SPAMMED through the contact form. The sign up feature could end up spamming any email address given to it so we can't afford experimenting with no captcha-like solution there.

In conclusion, it is designed to go to that challenge only in a rare case when the checkbox didn't convince the AI you were human.