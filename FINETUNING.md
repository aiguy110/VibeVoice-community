# Finetuning

More instructions coming soon.

VibeVoice finetuning works wonders - both for adaptipng VibeVoice to new languages and for better voice cloning of a single voice.

Join the [Discord](https://discord.gg/ZDEYTTRxWG) for support. Also take a look at [voicepowered-ai/VibeVoice-finetuning](https://github.com/voicepowered-ai/VibeVoice-finetuning).

## Notes

* **Training without voice cloning (recommended for single-speaker models):** For fine-tuning VibeVoice on a SINGLE voice, it is often beneficial to completely disable voice prompts during training and avoid voice cloning during inference. This can lead to more natural speech generation.
  * **To disable voice prompts during training:** Simply omit the `--voice_prompts_column_name` parameter (it now defaults to `None`)
  * **During inference:** Use the `--disable_prefill` flag with the inference script
  * **Note:** If you train without voice prompts, voice cloning will not be supported on your fine-tuned model
  * **Alternative approach:** You can also set `voice_prompt_drop_rate` to `1.0` to probabilistically drop all voice prompts, though the new approach (omitting `--voice_prompts_column_name`) is cleaner

## Example Script

Example script for training WITH voice cloning support:

```bash
python -m vibevoice.finetune.train_vibevoice \
    --model_name_or_path vibevoice/VibeVoice-1.5B \
    --dataset_name vibevoice/jenny_vibevoice_formatted \
    --text_column_name text \
    --audio_column_name audio \
    --voice_prompts_column_name audio \  # Set to 'audio' to enable voice cloning (auto-generates prompts from audio)
    --output_dir finetune_vibevoice_zac \
    --per_device_train_batch_size 8 \
    --gradient_accumulation_steps 16 \
    --learning_rate 2.5e-5 \
    --num_train_epochs 1 \
    --logging_steps 10 \
    --save_steps 100 \
    --eval_steps 100 \
    --report_to wandb \
    --remove_unused_columns False \
    --bf16 True \
    --do_train \
    --gradient_clipping \
    --gradient_checkpointing False \
    --ddpm_batch_mul 4 \
    --diffusion_loss_weight 1.4 \
    --train_diffusion_head True \
    --ce_loss_weight 0.04 \
    --voice_prompt_drop_rate 0.2 \
    --lora_target_modules q_proj,k_proj,v_proj,o_proj,gate_proj,up_proj,down_proj \
    --lr_scheduler_type cosine \
    --warmup_ratio 0.03 \
    --max_grad_norm 0.8
```

**For single-speaker training WITHOUT voice cloning** (recommended for better quality), simply omit the `--voice_prompts_column_name` parameter:

```bash
python -m vibevoice.finetune.train_vibevoice \
    --model_name_or_path vibevoice/VibeVoice-1.5B \
    --dataset_name vibevoice/jenny_vibevoice_formatted \
    --text_column_name text \
    --audio_column_name audio \
    --output_dir finetune_vibevoice_zac_no_cloning \
    --per_device_train_batch_size 8 \
    --gradient_accumulation_steps 16 \
    --learning_rate 2.5e-5 \
    --num_train_epochs 1 \
    --logging_steps 10 \
    --save_steps 100 \
    --eval_steps 100 \
    --report_to wandb \
    --remove_unused_columns False \
    --bf16 True \
    --do_train \
    --gradient_clipping \
    --gradient_checkpointing False \
    --ddpm_batch_mul 4 \
    --diffusion_loss_weight 1.4 \
    --train_diffusion_head True \
    --ce_loss_weight 0.04 \
    --lora_target_modules q_proj,k_proj,v_proj,o_proj,gate_proj,up_proj,down_proj \
    --lr_scheduler_type cosine \
    --warmup_ratio 0.03 \
    --max_grad_norm 0.8
```

Note: When using a model trained without voice cloning, remember to use `--disable_prefill` during inference.

## Notes

- Currently, only single-speaker finetuning is supported. Podcast fine-tuning is not supported yet.
- This is an unofficial finetuning implementation, it has not been validated by the original authors.
- The `voice_prompts_column_name` parameter controls voice prompt handling:
  - **If omitted (default):** Voice prompts are completely disabled. This is recommended for single-speaker models and corresponds to using `--disable_prefill` during inference.
  - **If set to `audio`:** The same audio file is used for both training data and voice prompts (as shown in the example above). The dataset will auto-generate voice prompts by randomly cropping segments from the target audio.
  - **If set to a custom column name:** Your dataset must include that column with dedicated voice prompt files (short audio clips that capture the target speaker's voice characteristics).
- The dataset text/transcript must be in the format of "Speaker X: text", even if there is only one speaker. Example: `Speaker 1: Hello, how are you?`
- The default dataset is the Jenny (Dioco) dataset. This is a small dataset for testing purposes and each segment is only a few seconds long. The model may struggle to generate long audio with this dataset.
