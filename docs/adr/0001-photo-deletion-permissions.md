# Preserve photo deletion access across sign-in and sign-out

Record the uploading browser’s guest-session ID on every photo and the uploader’s user ID when signed in. The backend permits deletion when either identity matches or the requester owns the event, whether uploads are open or closed.

Guests can undo an upload from the same browser after signing in or out, and signed-in uploads can also be removed from another device using the same account. This deliberately allows someone sharing the browser profile to remove its uploads while its guest cookie is valid. Earlier anonymous uploads stay associated solely with the guest session when someone later signs in.
