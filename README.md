# Content Matters

Project page for **Content Matters: Characterizing Reconstruction Behavior in Neural Video Representations**, by Muhammad Hannan Akhtar, Amira Azim, Dara Varam and Ihab Amer (American University of Sharjah). Accepted at the ACM Multimedia Systems Conference (MMSys '27), Ghent, Belgium.

**Page: https://daravaram.github.io/ContentMatters/**

We train three neural video representations (NeRV, HNeRV and SNeRV) on each of 47 videos and ask what makes a video hard to reconstruct, whether the source alone can tell, and whether that helps choose a model.

## The page

One static file, `index.html`, with its images in `media/`. No build step: GitHub Pages serves the `main` branch as it is. The narrated video, its captions and its poster are in `media/` too.

The numbers come from the paper and its result files. The motion of each video and its gap to x265 were read off the paper's figures. They reproduce the paper's motion tiers and its correlations with PSNR, VMAF and temporal LPIPS to within 0.006.

## Citation

```bibtex
@inproceedings{akhtar2027content,
  title     = {Content Matters: Characterizing Reconstruction Behavior in Neural Video Representations},
  author    = {Akhtar, Muhammad Hannan and Azim, Amira and Varam, Dara and Amer, Ihab},
  booktitle = {Proceedings of the 18th ACM Multimedia Systems Conference (MMSys '27)},
  address   = {Ghent, Belgium},
  year      = {2027},
  note      = {To appear}
}
```

## Credits

The video frames in `media/` are from the [UVG dataset](https://ultravideo.fi/dataset.html) (Mercat et al., 2020), shared under a Creative Commons BY-NC license.
