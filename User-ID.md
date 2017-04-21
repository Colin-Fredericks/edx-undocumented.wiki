Type %%USER_ID%% into a text or raw HTML element to see what it does. (Hint: it shows you your own hashed user id.)

If you're in Studio it will just say "student". If you're in the LM is works fine, but doesn't seem particularly useful. However, if you tack this onto the end of a URL, you can pass the user's hashed ID along to outside tools. This is most often used for embedded Qualtrics surveys, to link the user's response to their edX account.

Note that edX has multiple different hashed IDs, used for different purposes. This is not the one passed to LTI tools, for example.