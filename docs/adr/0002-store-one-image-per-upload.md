# Keep one full-resolution photo and derive its gallery thumbnail

Keep one full-resolution photo per upload. Accept JPEG and PNG, and convert HEIC to JPEG at its original pixel dimensions during upload processing. The converted JPEG is the full-resolution copy available to guests.

Generate a thumbnail from that photo for the all-photos grid so browsing uses less mobile data. Opening a photo loads the full-resolution file, and saving it from the photo viewer downloads that same file. The thumbnail can be regenerated from the full-resolution photo.

**Note (see ADR-0005):** saving an individual photo downloads that full-resolution file; a *separate* **organizer-only whole-album async zip export** (`album.export`) exists and does not contradict this record; native browser save can get a thumbnail element vs full-res element; ordering/filters unaffected. Storage model (one full-res + derived thumbnail; HEIC→JPEG original dims; no EXIF-strip mandate; originals not re-encoded; generated outputs quality 100; 25 MB in cap; sync processing) unchanged.
