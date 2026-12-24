## IR:IS MUSIQ Model Pack v1

Optional offline quality scoring for IR:IS 0.5.2-preview.3 and later. KonIQ estimates technical quality and AVA estimates aesthetics. Both run locally during group review.

### Install

1. Download **IRIS-MUSIQ-v1.zip** below and extract it.
2. Open **Settings → AI Models → Group Review → MUSIQ → Choose Folder**.
3. Select the folder containing **koniq.onnx** and **ava.onnx**. Keep both filenames unchanged.

If you already installed the experimental IR:IS MUSIQ pack, you can keep it. The scoring graphs are identical.

### Source and license

The IR:IS project converted Google's [MUSIQ KonIQ-10k v1](https://www.kaggle.com/models/google/musiq/TensorFlow2/koniq-10k/1) and [MUSIQ AVA v1](https://www.kaggle.com/models/google/musiq/TensorFlow2/ava/1) to ONNX with a fixed 384 × 288 RGB input and a single score per photo. The models were not retrained. IR:IS uses a center crop, so results can differ from full-image scoring.

This independent conversion is distributed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The ZIP includes LICENSE.txt, NOTICE.txt and individual file checksums. Google does not sponsor this release.

Original research by Junjie Ke, Qifei Wang, Yilin Wang, Peyman Milanfar and Feng Yang, [MUSIQ: Multi-scale Image Quality Transformer](https://arxiv.org/abs/2108.05997), ICCV 2021.

**ZIP SHA-256** `01d43779fd30e996b6fc3d5d13b80208e5d6685856d636e442a21caaf600aa4a`
