# Chronos developer log — public edition

**Beacon Computing Initiative** · Developer Seal: `CJB-DEV-2026-12`  
Public documentation · 2026-12-13

This edition preserves the original 75 entries and historical dates of the internal retrospective (P0017/D000001/R0001), followed by 14 entries documenting December 13 research and integration work. Private evidence links, source indexes and checkpoint fingerprints are omitted; private corpus references are generalized. The entries describe contemporaneous requests, packages, observations and reports, not a reconstructed Git commit history. Dates are Pacific Standard Time. Historical workstation results have not been rerun for this release.

## 01 · Scheduling comes first

The original brief and the four Alpha packages

### CHR-001 · A daily planner gets a name

**2026-12-01 06:57 PST** · Brief  
The project lead requested for a web app that could manage his daily schedule with Qwen as an assistant. The first discussion named it BCI Chronos — Personal Intelligence & Scheduling.


### CHR-002 · Plan a month at a time

**2026-12-01 06:58 PST** · Decision  
The project lead requested for an assistant that could take initiative and import an entire month. He approved the first build at 06:59. The first implementation kept calendar writes under his control.


### CHR-003 · Alpha01 stores and reviews events

**2026-12-01 07:01 PST** · Package  
The local app used SQLite and a separate llama.cpp server. It previewed CSV, JSON and nonrecurring ICS events, skipped duplicate title and time combinations, and logged approved imports and completions. Qwen could advise on the schedule.


### CHR-004 · UI02 separates the daily workflow

**2026-12-01 07:08 PST** · Package  
The first redesign put Today, Monthly plan, Assistant and Activity in the navigation. A daily timeline, an objective form and a review dialog made the approval step visible before import.


### CHR-005 · UI03 adds month navigation and planning prompts

**2026-12-01 07:25 PST** · Package  
Previous and next month controls let the operator move through the calendar. Two shortcuts asked Qwen to review workload bottlenecks or suggest priorities for the week.


### CHR-006 · UI04 gives the assistant a voice

**2026-12-01 07:26 PST** · Package  
The interface gained Listen and Stop controls and a male voice sample. The first local speech module supported a configured Piper voice and an eSpeak fallback. The project lead then requested for more natural speech.


## 02 · The voice baseline

Foundation, the first synthesis failure and the approved sound

### CHR-007 · Start a standalone Linux build

**2026-12-01 07:28 PST** · Decision  
The brief shifted from revising the Alpha interface to building a personal executive assistant. The new foundation would keep the monthly planner and run the language and voice models locally.


### CHR-008 · Foundation 1.0 separates the app from the models

**2026-12-01 07:30 PST** · Package  
The Ubuntu and Debian package combined FastAPI, SQLite, Qwen3-4B and Kokoro-82M. Chronos listened locally on port 8780 and used Qwen on 8081. The assistant remained read-only. Microphone capture and persistent agency were still ahead.


### CHR-009 · Kokoro rejects the speed input

**2026-12-01 07:49 PST** · Failure  
The first reported synthesis attempt sent an integer tensor to an ONNX input that required a float. The later voice module checks the declared input type and converts speed to float32 before inference.


### CHR-010 · Tune the male voice blend

**2026-12-01 07:53 PST** · Trial  
The v2 preview mixed Michael at 55%, Onyx at 30% and Fenrir at 15%. The initial preview ran at 0.96× speed. The next decision kept the blend and changed the pace.


### CHR-011 · Freeze CHRONOS-SIGNATURE-v2.1

**2026-12-01 07:55 PST** · Approved  
The project lead approved 1.25× speed without pitch shifting. The profile added 8% warmth near 180 Hz, reduced harshness by 12% near 5.5 kHz and applied 20 ms fades. The approval covered the preview.


### CHR-012 · Stage 06 makes the profile reproducible

**2026-12-01 07:57 PST** · Package  
The installer carried the approved voice code and baseline. Activation checked the model contract. The roadmap placed live Qwen playback and microphone input ahead of wake phrases, memory and authorized scheduling.


## 03 · Conversation and recovery

Voice input, streamed replies and the first failed health checks

### CHR-013 · Stage 07 adds push-to-talk input

**2026-12-01 07:59 PST** · Package  
The microphone module captured browser audio and passed it to local Whisper Base.en for transcription. Live microphone and end-to-end conversation tests were still pending at packaging.


### CHR-014 · Stage 08 starts speaking before the full reply

**2026-12-01 08:11 PST** · Package  
The chat endpoint streamed text. The browser queued phrases for speech and could cancel the active turn and stop playback. The goal was to shorten the wait for the first audible response.


### CHR-015 · Stage 09A prepares audio ahead of playback

**2026-12-01 08:14 PST** · Package  
The browser began requesting upcoming audio while earlier phrases played. A benchmark separated response timing from playback so that later changes could be tested against individual delays.


### CHR-016 · Stage 09 keeps recognition available between turns

**2026-12-01 08:25 PST** · Package  
The runtime package introduced a resident Whisper server on port 8082 and a Kokoro warm-up check. A status endpoint and benchmark made model readiness observable separately from the web page.


### CHR-017 · Stage 10 adds a hands-free mode

**2026-12-01 08:27 PST** · Package  
The microphone code detected speech boundaries, recognized variants of “Hey Chronos” and provided an interrupt control. Playback paused listening to limit feedback. Runtime qualification still had to pass before activation.


### CHR-018 · The files passed checks while all three endpoints failed

**2026-12-01 08:41 PST** · Failure  
The workstation verified the launcher, source, model files and native binaries. Connections to Qwen, Whisper and Chronos all failed at that observation. A server log mentioning a listener could not establish current health.


## 04 · Measuring the delay

From offline endpoints to a controlled speech benchmark

### CHR-019 · Stage 09 recovery removes a dependency

**2026-12-01 08:43 PST** · Recovery  
The recovery installer removed an unnecessary dependency on the Stage 09A package and included a Whisper server build. At 08:47 the operator still reported failed health checks and an unfinished shell command.


### CHR-020 · Three trials distinguish cold and warm response times

**2026-12-01 08:52 PST** · Report  
Whisper took 5.843, 5.342 and 5.296 seconds. Qwen’s first token fell from 8.53 seconds to about 0.17 on both warm trials. Kokoro took 1.866–1.966 seconds. The first token alone understated the wait for audible speech.


### CHR-021 · Stage 09I isolates thread-count effects

**2026-12-01 08:55 PST** · Package  
A comparative benchmark measured word error rate and timed synthesis at different thread counts. It kept the approved voice profile fixed so that the trials could compare runtime settings.


### CHR-022 · The JFK recording passes a recognition check

**2026-12-01 08:57 PST** · Report  
The session recorded a 3.524-second median with four Whisper threads and zero word errors on the JFK sample. Kokoro’s fastest reported real-time factor was 0.8585 at six threads. Four threads were recommended for shared use.


### CHR-023 · Stage 09J.2 records the running configuration

**2026-12-01 09:42 PST** · Report  
Whisper and Qwen each used four threads. Kokoro used four intra-operation threads and one inter-operation thread. The Stage 09J.4 capture preserved the streaming endpoint, transcription route, voice settings and running model commands.


### CHR-024 · A resource snapshot checks for competing inference

**2026-12-01 09:50 PST** · Measured  
Chronos accounted for about 3.78 GiB of memory. The snapshot showed no active ORBIT11 training or inference process. That narrowed the investigation to other sources of CPU load without establishing a single cause.


## 05 · The conversation interface

Latency evidence, the spherical visualizer and CH-11

### CHR-025 · CH-06–08 quantifies the first phrase delay

**2026-12-01 10:32 PST** · Measured  
Median time was 0.853 seconds to the first token, 3.118 to the first phrase and 5.477 to the full reply. Recognition took a median 2.352 seconds on a 3.676-second clip. All three transcripts changed words in the test sentence.


### CHR-026 · Capture the stack before changing the interface

**2026-12-01 10:35 PST** · Source  
The CH-08–10 source archive preserved five files covering the app, microphone, runtime, streaming and voice. All five hashes match the upstream manifest in the next candidate package.


### CHR-027 · CH-08–10 adds a conversation page

**2026-12-01 10:36 PST** · Package  
The candidate added /conversation with partial transcription, streamed text, queued speech and interruption. The project lead requested deployment with rollback and live checks at 10:37. The records do not confirm acceptance of this exact build.


### CHR-028 · Keep a sphere visible through every state

**2026-12-01 10:42 PST** · Decision  
The project lead specified a persistent spherical visualizer with BCI color transitions, a response feed and a text input. The design needed to communicate listening and speaking while keeping the same overall shape.


### CHR-029 · CH-11 reaches the local app

**2026-12-01 18:55 PST** · Live report  
The workstation report recorded 59.7 frames per second (FPS) active, 20.7 in standby and zero while hidden on Intel UHD. Conversation, transcription, interruption and integrity checks passed. A rollback snapshot was retained.


### CHR-030 · CH-11.2 adds motion driven by audio

**2026-12-01 19:25 PST** · Live report  
Inward vortices, regenerated particles and brightness changes responded to the microphone and synthesized speech. The report recorded 60.0 / 20.4 / 0 FPS and no service restart. A recorded browser fixture left physical microphone testing open.


## 06 · Memory, autonomy and rollback

The deployment boundary between CH-12–14 and CH-15–18

### CHR-031 · Identify the service that actually owns the app

**2026-12-02 10:29 PST** · Hold  
Staging passed 21 checks, but the running unit was chronos-ch11.service. The similarly named chronos.service was inactive. Deployment paused until the correct service and rollback path were identified.


### CHR-032 · The vortex becomes a desktop icon

**2026-12-02 10:36 PST** · Package  
Two watch-inspired concepts led to a Linux desktop entry and a set of scaled icons packaged at 10:38. This was a desktop branding change. The artwork alone establishes no smartwatch release.


### CHR-033 · CH-12–14 passes 21 of 21 live checks

**2026-12-02 10:41 PST** · Live report  
The deployment report confirmed on-disk memory under chronos-ch11.service. Retrieval took 14.7 ms and context assembly 32.4 ms in staging. Live checks covered conversation, speech, Whisper, interruption and recovery. Rendering stayed near 60 FPS.


### CHR-034 · CH-15–18 passes staged autonomy tests

**2026-12-02 11:10 PST** · Test report  
Level 3 and Level 5 scenarios exercised authorization, time and step limits, calendar and memory approvals, cancellation, recovery and journal persistence. The release still had to sustain the visualizer under live load.


### CHR-035 · Two live runs miss the 58 FPS threshold

**2026-12-02 11:10 PST** · Rollback  
The integrated runs measured 54.6 and 50.7 FPS, short by 3.4 and 7.3 FPS. Automatic rollback restored CH-12–14. The newer candidate remained staged. This is the last confirmed live release change in the records reviewed.


### CHR-036 · Record the architecture after rollback

**2026-12-02 17:48 PST** · Design  
A system map followed the status review. The next engineering question was how to isolate rendering from intelligence work while preserving the memory database, authorization checks and the 58 FPS requirement.


## 07 · From maintenance to migration

CH-18.1, the bridge proposal and the native experiment

### CHR-037 · Consider a ChatGPT bridge

**2026-12-03 10:32 PST** · Proposal  
The proposed bridge would exchange approved context, authenticate requests and log authorized actions. The discussion identified no established connection. No deployment record accompanied the design.


### CHR-038 · CH-18.1 prepares a read-only performance audit

**2026-12-03 12:50 PST** · Package  
The script inventories source files and samples service and resource state. It explicitly records that it does not measure FPS or authorize a release. No completed audit or later promotion was located. CH-19 and CH-20 stayed on the roadmap.


### CHR-039 · Keep Chronos independent of governance

**2026-12-08 17:54 PST** · Decision  
The architecture discussion preserved Chronos as a separate application while ORBIT11 research continued. A later experiment could use a native model without transferring the assistant’s calendar and memory permissions to that model.


### CHR-040 · Prepare an authorized research corpus

**2026-12-10 23:59 PST** · Dataset preparation  
A private research corpus was deduplicated and partitioned by source thread. Privacy review and provenance remained required. No source messages or personal identifiers are published.

### CHR-041 · Prepare an ORBIT11 migration inspector

**2026-12-11 00:03 PST** · Package  
The migration script inspected model candidates and targeted chronos.service. The earlier live release had used chronos-ch11.service. This difference matters when interpreting the subsequent service output.


### CHR-042 · The inspected unit is inactive and Qwen references remain

**2026-12-11 00:06 PST** · Observed  
The source snapshot showed Qwen calls in app.py, chronos_intelligence.py and latency.py. It showed chronos.service disabled and inactive. The snapshot did not establish whether chronos-ch11.service was running.


## 08 · Native engineering checks

What the migration preflight and adapter tests established

### CHR-043 · The migration stops before activation

**2026-12-11 00:14 PST** · Hold  
The operator reported missing instruction and approval records and a Chronos-Foundation checkout that the development launcher could not use. Neither workspace changed during this attempt. The preflight produced no deployable migration candidate.


### CHR-044 · Isolate the working components

**2026-12-11 00:14 PST** · Test report  
Candidate J and the classifier regressions passed. A temporary database passed calendar and memory approval tests. Whisper CLI transcribed Kokoro speech. The frozen model had 1,223,587 parameters and an untrained decoder. Live rollback remained untested.


### CHR-045 · Audit the dataset before training

**2026-12-11 00:40 PST** · Measured  
The audit verified five manifest entries, the dataset schema and the two split counts. It found zero thread overlap. The lineage structure passed, but the source binding and owner privacy review remained open. The training script required pinned inputs.


### CHR-046 · CHR-A01 passes eight synthetic tests

**2026-12-11 00:47 PST** · Measured  
The 128 → 32 → 128 residual adapter added 8,352 parameters. Synthetic loss fell from 5.501646 to 0.036613. The fixture checked isolation of the base model, gradient flow, reload and digest binding. It did not train on private corpus data.


### CHR-047 · CHR-F01 revises the identity check

**2026-12-11 00:52 PST** · Revision  
The first script required bitwise equality and hard-coded the output size. R2 retained exact equality for the adapter’s input and output context, checked vocabulary size and finite values, then allowed small floating-point differences in logits.


### CHR-048 · Recover the untrained native checkpoint

**2026-12-11 00:54 PST** · Test report  
The operator reported successful pin checks, strict tensor loading, adapter gradients, unchanged base weights and binary reload. The checkpoint was suitable for engineering trials. Language quality and deployment remained on hold.


## 09 · Training the native decoder

Two separate baselines and a new run with a larger budget

### CHR-049 · Build the two-phase trainer

**2026-12-11 00:57 PST** · Package  
The first phase updated the decoder. The second trained the residual adapter with the decoder frozen. The trainer checked the dataset, native source files, checkpoint fingerprints, plan approval and record lengths before starting.


### CHR-050 · The earlier developer log records a missing script

**2026-12-11 01:03 PST** · Snapshot  
The overnight log reported a missing local trainer and no confirmed training start. Its individual Chronos copy followed at 01:08. This entry preserves what was known then. Later terminal reports document the recovery.


### CHR-051 · Native-02 prepares a smaller working set

**2026-12-11 01:22 PST** · Report  
The native trainer admitted 2,452 training and 197 evaluation records after context and target-length checks. With two CPU threads, the starting evaluation loss was 5.868815. These counts describe the run, while 4,298 and 323 describe the archive.


### CHR-052 · Confirm that the first epoch is advancing

**2026-12-11 01:25 PST** · Report  
Training loss fell from 4.260491 at step 50 to 2.824054 at step 1,000. Throughput rose from about 696 to 713 tokens per second. These progress readings came from training batches, before the evaluation comparison.


### CHR-053 · Native-02 completes both phases

**2026-12-11 01:45 PST** · Report  
Three decoder epochs and three adapter epochs produced evaluation losses of 2.242398 for the decoder and 2.231747 with the adapter. The next experiment started from the decoder alone. The independent holdout remained unused.


### CHR-054 · Native-03 starts from the Native-02 decoder

**2026-12-11 01:48 PST** · Report  
The extended trainer pinned the preceding decoder and prepared budgets of 47 decoder epochs and 20 adapter epochs. The stored training plan identifies this run. The actual stopping counts were lower than those budgets.


## 10 · Checkpoint selection

Training progress, evaluation and the adapter repair experiment

### CHR-055 · Track the first six extended epochs

**2026-12-11 02:04 PST** · Report  
Decoder evaluation loss moved from 2.189423 at epoch one to 2.158456 at epoch four. It rose briefly to 2.159504 at epoch five and fell to 2.151608 at epoch six. The following epoch produced the selected checkpoint.


### CHR-056 · Add an observer for long runs

**2026-12-11 02:05 PST** · Package  
The benchmark utility watched the training log and wrote five-epoch reports tied to the Native-03 plan. It read training progress without modifying the model or deciding which checkpoint to deploy.


### CHR-057 · Support interruption and resume

**2026-12-11 02:13 PST** · Package  
The recovery trainer checked checkpoint hashes, phase order, the plan and finite evaluation metrics before resuming. It could save a partial checkpoint on interruption. Packaging this capability does not establish that a restart occurred.


### CHR-058 · Native-03 finishes 15 decoder and five adapter epochs

**2026-12-11 11:09 PST** · Report  
The best decoder reached 2.144629 evaluation loss and perplexity 8.54. The best reported trained adapter reached 2.147110. Lower loss was better, so this adapter failed to improve the extended decoder despite the earlier Native-02 gain.


### CHR-059 · CHR-F08-R1 isolates adapter repair

**2026-12-11 11:14 PST** · Package  
The repair experiment left the decoder and original run read-only. It weighted gradients by token count, accumulated updates and tried three learning rates. The target was evaluation loss of 2.143629 or lower.


### CHR-060 · The repair trial is still in progress

**2026-12-11 11:47 PST** · Report  
At a learning rate of 0.00003, the first epoch reached loss 2.148428 and perplexity 8.571. The operator reported 800 of 2,452 examples processed in epoch two. No final repair result in the reviewed records established a qualified replacement.


## 11 · Checking what the model learned

Behavioral tests, export lineage and controlled experiments

### CHR-061 · CQB-001 defines a behavioral benchmark

**2026-12-11 11:47 PST** · Package  
The runner defined 13 fictional scenarios with five typed checks each. Three repeats would produce 195 checks per profile. This was the specification for a local chat endpoint. The later native probe used a different scoring method.


### CHR-062 · Trace the exported decoder and adapter separately

**2026-12-11 11:57 PST** · Hold  
The decoder matched epoch 07. The adapter’s base weights showed zero drift, yet its export did not match the trained adapter checkpoints. The operator reported three of five component checks passing. The export needed separate inspection.


### CHR-063 · The exported adapter leaves the decoder unchanged

**2026-12-11 13:39 PST** · Report  
The output projection weights and bias were zero. A trained adapter did change the signal, with a reported residual-to-input ratio of 4.14%. These results separated an inactive export from an active candidate that failed to improve validation.


### CHR-064 · OFD-01 compares the export with the control

**2026-12-11 14:08 PST** · Measured  
Across 197 examples, the identity path and decoder-only control produced the same loss and zero change in the most likely token. The diagnostic took no optimizer steps. It could not establish that adapter width was the limiting factor.


### CHR-065 · OFD-02 tests whether the context matters

**2026-12-11 14:13 PST** · Measured  
Swapping context increased loss from 2.144629 to 2.148868. Removing it increased loss to 2.168485. On 16 synthetic pairs, both control and adapter preferred the correct answer 50% of the time and generated no exact answers.


### CHR-066 · OFD-03 rejects all 12 candidate checkpoints

**2026-12-11 14:33 PST** · Measured  
The development comparison used 24 examples. No candidate passed the preliminary gate and the highest exact-generation score was zero. The result files share the same digest, so this log counts them as a single experiment.


## 12 · Qualifying the decoder

The selected decoder, the context experiment and the native probe

### CHR-067 · Separate memorization from generalization

**2026-12-11 15:42 PST** · Measured  
All eight tokenizer round trips passed. The native decoder and full conversation model reproduced the synthetic training examples exactly. The adapter alone scored zero. The independent holdout was untouched. Two identical reports describe this test.


### CHR-068 · OFD-05 ends without a qualifying candidate

**2026-12-11 16:11 PST** · Report  
The operator reported 7,488 steps, 7.81% exact answers, 59.38% factual discrimination and 100% termination. private corpus loss reached 2.206524. Reliable stopping did not guarantee correct answers. The experiment produced no release candidate.


### CHR-069 · TOK-01 expands the experimental context window

**2026-12-11 16:13 PST** · Measured  
The derivative doubled capacity from 512 to 1,024 positions and contained 1,354,659 parameters. The original short-context outputs matched, and full-length forward and backward passes succeeded. Long-context learning and independent testing remained open.


### CHR-070 · Reconcile the final training log with the export

**2026-12-11 20:02 PST** · Measured  
Native-03 reduced decoder loss from 2.242398 to 2.144629, a 4.36% improvement. Adapter epoch five ended at 2.150373 and triggered early stopping. The exported adapter retained 2.144629, adding no gain. The team had yet to run the final holdout.


### CHR-071 · Native CQB corrects end-of-sequence handling

**2026-12-11 20:07 PST** · Revision  
The first native runner was followed by v1.1 at 20:09. It preserved generated tokens, tracked whether the model emitted an end-of-sequence token (EOS) and used a synthetic marker only for display. It added four regression cases.


### CHR-072 · The decoder passes zero of 13 native probes

**2026-12-11 20:10 PST** · Failure  
The operator later supplied the result from Native-R2-20261211-201015.json. Five responses gave the wrong answer. Eight hit the token limit without EOS. This was a decoder-only run. It did not establish results for every adapter candidate.


## 13 · Latest recorded work

The requested preview and the evidence still missing

### CHR-073 · Connect the latest Chronos baseline to the GUI

**2026-12-11 21:07 PST** · Request  
The project lead requested to interact with the updated model through the existing interface. The requested baseline was the selected Native-03 decoder. The larger context experiment had no recorded promotion to this role.


### CHR-074 · Keep the native preview separate from operational actions

**2026-12-11 21:08 PST** · Proposal  
The proposed research preview would use the private decoder for text, keep Whisper input and Kokoro output, and isolate calendar writes and persistent memory. No installation record or successful GUI round trip was found.


### CHR-075 · Preserve the last known state of each branch

**2026-12-12 · Retrospective** · Review  
The application history ends with CH-12–14 restored. The native history ends with a trained decoder, a failed behavioral probe and an unverified GUI proposal. The available records establish neither a production cutover nor retirement of Qwen.


## 14 · Native developer-assistant specialization

December 13 engineering work — reported candidate results and research packages

### CHR-076 · Establish the CITADEL integration boundary

**2026-12-13 · Decision / candidate report**  
CHRONOS is the authoritative specialized intelligence development track; CITADEL consumes qualified builds. The native Generation 11 integration candidate reportedly passed 33 regression and integration tests, including bounded sequence compilation and checkpoint integrity. Complete CINT acceptance, production activation and the live model identity remain unverified. CITADEL development and CHRONOS training proceed independently.

### CHR-077 · Define operational learning without live weight mutation

**2026-12-13 · Architecture decision**  
CITADEL is the origin of deployment performance evidence. The target architecture includes locally filtered, authorized ingestion, benchmark history and an autonomous maintenance controller that can initiate offline training when necessity, evidence, permissions and recovery prerequisites pass. Customer content is excluded from routine telemetry. Automatic production activation is a separate release decision. This is a design requirement, not an implemented controller.

### CHR-078 · Acquire Amazon MASSIVE for assistant intent research

**2026-12-13 · Dataset preparation**  
The English source contained 16,521 annotated requests. MASSIVE supplies intent and slot supervision rather than complete assistant conversations. The initial conversion preserved source annotations, original splits and provenance; 901 records were quarantined for duplicate, conflicting, empty or privacy-review conditions.

### CHR-079 · Refine the personal-assistant curriculum

**2026-12-13 · Package report**  
CHR-PER-MASSIVE-V2 retained 15,620 source records and added 15,620 rule-derived planning supplements, for 31,240 compiled sequences. The native vocabulary was 303 tokens with a 1,024-token context. Structural verification passed; independent semantic review remained outstanding. No inferred action was treated as a verified execution outcome.

### CHR-080 · Reorient the corpus toward software developers

**2026-12-13 · Package report**  
CHR-DEV-MASSIVE-V3 produced 15,620 developer-assistant prompt/response pairs across 60 inherited intent categories: 10,929 train, 1,904 validation and 2,787 test. Exact normalized prompt and response duplicates were reported as zero. Project identities were separated across splits. Shared generation templates still limit semantic diversity and the independence of evaluation.

### CHR-081 · Execute the native DEV-02 training experiment

**2026-12-13 · Measured**  
CHR-TRAIN-DEV-02 trained the native decoder for two epochs using the expanded 1,354,659-parameter ORBIT11-derived parent; the encoder was frozen. The run took 1,032.247 seconds and selected epoch two. The report records 42 changed tensors and unchanged frozen tensors. Training was experimental, not production admission.

### CHR-082 · Quantify held-out token learning

**2026-12-13 · Measured**  
Validation loss decreased from 2.823974845 to 1.532513733 (45.73%). Test loss decreased from 2.824728438 to 1.528487242 (45.89%); teacher-forced test token accuracy increased from 22.14% to 53.90%. No complete teacher-forced test sequence matched exactly. These gains establish improved target prediction within this curriculum, not general intelligence.

### CHR-083 · Detect free-generation deficiencies

**2026-12-13 · Failure / diagnosis**  
Neither parent nor candidate reproduced any of the 12 sampled targets exactly. Natural EOS termination fell from five of 12 to one of 12. Candidate outputs exhibited repetition, incorrect entity references and weak request grounding. Possible causes include conditioning, exposure bias, supervision balance and insufficient training; the experiment does not isolate the cause. Historical retention and ability classification were not run.

### CHR-084 · Specify a before-and-after intelligence benchmark

**2026-12-13 · Package**  
A 60-question diagnostic was prepared: 48 automatically scored and 12 qualitative cases covering computation, software, logic, intent, diagnostics, context and language. The intended baseline is the actual CITADEL-bound checkpoint, with its lineage checked against the DEV-02 parent. The independent benchmark has not been reported as executed.

### CHR-085 · Locate the reasoning sources

**2026-12-13 · Source inventory**  
Local ProofWriter OWA and CWA partitions and CLadder JSON/CSV resources were identified. Open-world reasoning was selected to distinguish true, explicitly false and unknown conclusions. Aggregate and overlapping copies were excluded from the proposed training scope. CLadder was reserved for causal evaluation rather than training.

### CHR-086 · Compile the native reasoning curriculum

**2026-12-13 · Package report**  
CHR-LOGIC-V1 retained 473,983 ProofWriter question sequences (330,812 train, 48,135 validation, 95,036 test) plus 8,440 CLadder evaluation sequences, for 482,423 total. Context overflow was quarantined rather than silently truncated. Original logical premises and proof evidence were preserved. The stratified pilot contains 2,000 training, 500 validation and 500 test records drawn from the larger corpus.

### CHR-087 · Independently verify source projection

**2026-12-13 · Qualification report**  
The local qualification report returned STRUCTURAL_PASS_REVIEW_HOLD and source projection independent verification PASS. It confirms the 1,024-token context ceiling and pilot counts. Split isolation covers exact normalized theory sentence multisets and source IDs, not semantic isomorphism. The report explicitly records training authorization false and semantic proof verification not run.

### CHR-088 · Check the pilot conclusions independently

**2026-12-13 · Audit report**  
A subsequent pilot audit reportedly matched all 3,000 labels using explicit facts, negation and forward rule application: 2,000 training, 500 validation and 500 test. This checks entailment labels, not every original proof graph or the full corpus. Source-rights review remains outstanding.

### CHR-089 · Prepare controlled reasoning training

**2026-12-13 · Package / HOLD**  
CHR-LOGIC-TRAIN-01 defines three independent arms from the same DEV-02 review checkpoint: frozen encoder, final encoder block and normalization trainable, and fully trainable encoder representation; all train the decoder and keep unused classification heads frozen. Proposed budgets are five epochs, batch four and learning rate 0.0003. Free-generation and constrained-choice accuracy, balanced class scores, proof-depth breakdowns, shuffled-input controls and retention testing distinguish learned reasoning from target prediction. Data-only checks were reported passing; native baseline inference and comparative training remain unexecuted in the reviewed evidence. Training requires explicit authorization and source-rights qualification. Production remains HOLD.
