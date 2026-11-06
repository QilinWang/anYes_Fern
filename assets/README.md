# Saved Lorenz forecast animation

The GIF and reduced-motion still show **existing model output**, captured from
the [public Fern research player](https://fern-forecasting.netlify.app/research/#real-fern).
This is a later **Gaussian NLL + mean-Huber checkpoint**, with weight 1 on each
term. It is separate from the ICML paper's Huber point-forecast experiments.

- Data: [public saved tensor file](https://fern-forecasting.netlify.app/data/fern-lorenz-nll-plus-huber.forecast-examples.safetensors).
- SHA-256: `4661aff17b7cf51b5f4af5e4046b957a1d0c847e792d23dc810ccb71bcc0f3ee`.
- Selection: the **middle** of the three saved test examples (file window index 1).
- Original Lorenz units; 192 history steps, 192 future steps, 32 saved sample paths.
- Ochre: truth. Bright blue: point forecast. Faint blue: sample paths. The moving blue points are the saved samples at the cursor.
- The wireframe is the 90% region of a Gaussian fitted to those 32 x/y/z sample points. Each channel is modeled separately; draws are paired by saved sample index. This display is distinct from the learned transport over future time steps, and it is not a calibration guarantee.
- Capture: 96 frames, forecast steps 2, 4, …, 192; 80 ms per frame, looping over 7.68 seconds. No interpolated trajectories or regenerated predictions. The still shows forecast step 64.
- The displayed point error is the Euclidean distance between the saved point forecast and truth at the cursor. Every captured frame was checked against the source tensor values.
- The sanitized public file does not carry the training seed. The GIF makes no seed comparison or claim about the ICML test aggregate.

No training or inference was run for these assets. Browser layout and GIF
encoding were prepared with AI assistance under Qilin Wang's direction; the
saved prediction values were not edited. The original model, training code
and paper are Qilin Wang's work.
