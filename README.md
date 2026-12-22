# profiles

Interactive flamegraphs that I link from GitHub comments, served by GitHub Pages. They are made with tachyon (`profiling.sampling`, the sampling profiler of Python 3.15).

To add one, use one folder per PR or issue:

```bash
mkdir -p scipy-9
python3.15 -m profiling.sampling run --flamegraph -o scipy-9/main.html script.py
git add scipy-9 && git commit -m "add scipy-9" && git push
```

The page is then at `https://cakedev0.github.io/profiles/scipy-9/main.html`. Don't rename or delete files: old comments link to them.

## Profiles

- `scipy-9`: `import scipy.special, scipy.stats, scipy.signal, scipy.ndimage` with different SciPy versions, for [cakedev0/scipy#9](https://github.com/cakedev0/scipy/pull/9): [1.18.1](https://cakedev0.github.io/profiles/scipy-9/1.18.1.html), [2.0.0rc1](https://cakedev0.github.io/profiles/scipy-9/2.0.0rc1.html), [2.0.0rc1 with the PR](https://cakedev0.github.io/profiles/scipy-9/2.0.0rc1-pr.html)
