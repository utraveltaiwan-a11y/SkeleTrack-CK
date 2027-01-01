# SkeleTrack-CK

**Finding a walking dog and 17 body points in ordinary phone videos, with models trained without external pretrained weights by a three-person team in Taiwan.**

[中文說明](#中文說明) | [Technical report (PDF, English)](report/SkeleTrack-CK_technical_report_v1.2_EN.pdf) | [技術報告（PDF，中文）](report/SkeleTrack-CK_technical_report_v1.2_ZH.pdf)

![SkeleTrack-CK drawing a skeleton on a walking Australian Shepherd](images/demo.gif)

*Taffy, one of our own dogs. She is also in the training data, so this clip shows what the output looks like, not how accurate the model is.*

## What it is

SkeleTrack-CK measures how a dog walks from a phone video. It has two parts:

| Part | What it does | Architecture | Starting weights |
|---|---|---|---|
| **SkeleTrack-CK Detect** | Finds the dog and draws a box around it | ResNet-18, 384×384 input, about 12.7 M parameters | Our own pose model |
| **SkeleTrack-CK Pose** | Locates 17 body points, including all four paws | ResNet-18 with 3 deconvolution layers, 256×256 input, about 15.9 M parameters | Random |

At run time, each part uses five models: Detect votes over three neighboring frames, and Pose runs on the original and mirrored image. Step count, stride and stance time are then computed from the paw tracks. Only step count has been compared with manual counts so far. The aim is to compare a dog with its own past and tell the owner when something differs. Giving that signal before a person could see the change is our long-term goal. We have not demonstrated it yet.

The letters C and K stand for Chen and Ko, the surnames of the team members.

## Results

All pose models were given the same bounding boxes and scored on the same 1,163 paws from 37 dogs. Of these, 20 dogs (746 paws) were never used in training. The other 17 dogs also appear in our training data, so they were scored by cross-validation models that had not seen them. On the 20 unseen dogs alone, we scored 76.7 and SuperAnimal 75.0.

**Correction, December 31, 2026 (v1.1):** version 1.0 reported a score of 78.1 on 45 dogs. We later found that the models scoring 8 of those dogs had been trained on images of them. We removed the 8 dogs and recomputed the scores of all four models. Our score is now 76.2, and the conclusions about how we compare with the other models did not change. The report gives the details.

**Correction, January 1, 2027 (v1.2):** the training data contain 76 dogs, not "about 75". The images, the labels and all scores are unchanged.

| Pose model | Score | Accurate (error ≤ 5% of body length) | Gross error (> 20%) | Ours minus this model (95% CI) |
|---|---:|---:|---:|---:|
| **SkeleTrack-CK Pose** | **76.2** | 61.7% | 9.2% | |
| SuperAnimal | 75.8 | 57.6% | 5.9% | +0.4 (−3.9 to +4.6) |
| ViTPose++ (large) | 72.2 | 49.6% | **5.2%** | +4.0 (−1.9 to +9.9) |
| RTMPose (medium) | 64.9 | 39.9% | 10.1% | +11.3 (+6.2 to +16.3) |

Score = (accurate% + 100 − gross error%) ÷ 2.

**How to read this.** Our score is statistically indistinguishable from SuperAnimal and ViTPose++, and higher than RTMPose. ViTPose++ makes clearly fewer gross errors than we do. The labels follow our own annotation convention, which favors our model on the "accurate" column. After removing each model's constant placement offset, ViTPose++ scores 79.4, SuperAnimal 77.0 and ours 76.4, still within the margin of error. Ours is an ensemble of five models and the others are single models, so computing cost is not equal.

## Data

- 1,689 training images of 76 dogs, with 25,929 labeled points
- Dogs reserved for testing are on a locked list, and a program checks the list before every training run
- No external weights were used. For 55% of the training images, labeling started from points proposed by the public model RTMPose, and people then checked or corrected them

## Known limitations

- **Owner-recorded videos are our weakest case.** On 199 paws from 6 dogs we scored 68.3, and SuperAnimal scored 76.6.
- **Left and right legs get confused.** This caused 37 of the 60 gross errors on the 20 dogs never used in training.
- **The test set was reused** to compare earlier versions during development, so the results may be optimistic.
- **We changed our acceptance criterion** after seeing the scores of earlier versions. The report explains how.
- **Clinical value has not been shown.** We tested point positions and step counts, not whether disease can be detected.

## What is available here

This repository contains the technical report and a demonstration clip. Model weights, code, training images and test images are not included at this stage.

## How it was made

A team of three people, not a laboratory, built this with help from AI assistants (Anthropic Claude, OpenAI Codex and ChatGPT, Google Antigravity). The team collected the videos, checked the labels, made the decisions and is responsible for the content.

## Disclaimer

SkeleTrack-CK is a research prototype. It does not diagnose, treat or prevent any disease and does not replace an examination by a veterinarian. The names of other models and companies are used only for identification and do not imply endorsement.

© 2026 Pet Pass Team. All rights reserved.

---

## 中文說明

**用手機拍的影片找到走路中的狗，並點出 17 個身體位置。由台灣的三人小團隊自行訓練，沒有使用外部預訓練權重。**

- **找狗模型（SkeleTrack-CK Detect）**：在畫面裡框出狗的位置。
- **骨架模型（SkeleTrack-CK Pose）**：點出 17 個位置，包含四隻腳掌，再算出步數、步幅與踩地時間（目前只有步數跟人工數的比對過）。

我們想做的是讓狗跟自己的過去比，不一樣時提醒飼主。比人眼更早看出變化是長期目標，目前還沒有證明做得到。

**成績**：同一組狗框、同一份考題（37 隻狗、1,163 個腳掌）下，我們的總分是 76.2，SuperAnimal 75.8、ViTPose++ 72.2、RTMPose 64.9。我們與 SuperAnimal、ViTPose++ 的差距在誤差範圍內，分不出高下；比 RTMPose 高。37 隻裡有 20 隻從未進過訓練；另外 17 隻也在訓練資料裡，由沒看過牠們的分組模型作答。ViTPose++ 的離譜錯誤明顯比我們少。

**更正（2026 年 12 月 31 日，第 1.1 版）**：第 1.0 版寫的是 45 隻狗、78.1 分。後來我們發現，其中 8 隻有影像被作答的模型練過，因此把這 8 隻拿掉，四個模型全部重算。我們的分數變成 76.2，與其他模型的高低結論不變，詳情寫在技術報告裡。

**更正（2027 年 1 月 1 日，第 1.2 版）**：訓練資料的狗數由「約 75 隻」改為 76 隻。影像、標註與所有成績都不變。

**目前的弱點**：飼主自己拍的影片（68.3，SuperAnimal 是 76.6）、左右腳認錯。其他限制寫在技術報告裡。

**這裡有什麼**：技術報告與示範動畫。模型檔、程式、訓練影像與考題影像目前不提供。

**聲明**：這是研究原型，不能診斷、治療或預防任何疾病，也不能取代獸醫師檢查。提到其他模型與公司名稱只為說明，不代表獲得其背書。