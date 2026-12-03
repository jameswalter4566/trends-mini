# trendsgate — archived before close (2026-12-02)

The mainnet deployment `7VMUCakFHhawRhz7YoUUxZHakLuHo6WFrWMyf3ndRw9t` was CLOSED on 2026-12-02
to reclaim its 1.2738 SOL ProgramData rent (sent to fT3RjDr9xQmQHzMTejb4k9wZnFHwDzf8ydig8jBGJzi).

## What it was
Token-2022 transfer-hook program enforcing the anti-bundle / gated-launch rules for trends.fm:
- SELL legs (tokens flowing INTO a Meteora DBC vault) always allowed
- BUY legs and wallet-to-wallet transfers only allowed when the per-mint config PDA permits it
Used by the anti-bundle presale flow (launch -> window -> settle -> gated buy/sell).

## IMPORTANT: a closed program ID can never be redeployed
Solana permanently tombstones a closed program address. To recreate:
1. `cd anchor && anchor keys list` after generating a NEW program keypair
   (`solana-keygen new -o target/deploy/trendsgate-keypair.json --force`)
2. Update `declare_id!` in `programs/trendsgate/src/lib.rs` and `Anchor.toml` to the new ID.
3. Build with the same toolchain: **anchor 0.31.1** (`[toolchain]` in Anchor.toml).
4. `anchor deploy --provider.cluster mainnet` funded by any wallet; set upgrade authority as desired.
5. All existing Token-2022 mints that referenced the OLD hook program are permanently
   non-transferable — a new deployment only helps NEW launches (the hook program id is baked
   into each mint at creation).

## Artifacts
- `trendsgate-7VMUCak-mainnet.so` — exact ELF dumped from mainnet ProgramData
  (`BEFw5xfVcC2qJPCncUpDHMjbsYSauSH5U1QKPjhWxKV1`) immediately before close. 250,569 bytes.
- Source: `anchor/programs/trendsgate/src/lib.rs` (commit cab2d85 "feat(trendsgate): fork
  yolo-gate for anti-bundle launches").
- Upgrade authority at close: `76b4p85iyHfy6VXPKbw5k333cbVSkdc5kA2EumK6tqvE`
  (keypair: `anchor/yolo-authority.json`, NOT committed).
- The `3W3HG2GqQCirAMYnfy9Ze8VnZLTDbAxYZoe24TyCdfvC` id listed under `[programs.mainnet]`
  in Anchor.toml was never actually deployed; `7VMUCak...` (listed as devnet) was the real
  mainnet deployment.
- 52 config PDAs owned by the program (~0.055 SOL total) remain on-chain; they are only
  closeable by program instructions, which the program did not expose.
