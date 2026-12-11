# Fictional course-library walkthrough

This example uses invented course names and filenames. It is not an export from QUT or any real account.

1. Imagine a course called **Sample 101** with a module named **Week 2**, a handout named `sample-handout.pdf`, and an existing caption file named `sample-captions.vtt`.
2. The toolkit copies material the signed-in student can access into a local library. It can export captions that already exist; it does not create captions from video.
3. If the platform hides a listing or a file is unavailable, the output may be incomplete. Check the reported coverage instead of treating the local library as a full course backup.

To see the data handling without signing in, run `python -m unittest discover -s tests -v`. The fixtures are synthetic. Never share browser caches, grades or teaching material.
