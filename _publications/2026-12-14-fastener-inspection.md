---
title: "Fine-Grained Railway Fastener Inspection: Slot-Wise, ROI-Guided Recognition of Spike Presence and Looseness"
collection: publications
category: manuscripts
permalink: /publication/2026-12-14-fastener-inspection
excerpt: 'A two-stage, ROI-guided framework that predicts, for every spike position on a timber-sleeper fastener, whether a spike is present and whether it is loose.'
date: 2026-12-14
venue: 'Submitted to IEEE Transactions on Intelligent Transportation Systems (under review)'
paperurl: '/files/zhang2026fastener.pdf'
citation: 'Z. Zhang and Y. Tang, "Fine-Grained Railway Fastener Inspection: Slot-Wise, ROI-Guided Recognition of Spike Presence and Looseness," submitted to <i>IEEE Transactions on Intelligent Transportation Systems</i>, 2026.'
---

**Abstract.** On timber-sleeper track, tie plates are held down by cut spikes, and a missing or loose spike weakens the fastening and can lead to gauge widening and derailment. Such defects are still found mainly through manual inspection, which is slow and subjective. Camera-based methods could take over much of this work, but most give a whole fastener a single label, and none tells whether a spike still in place has worked loose. This paper changes both what the network is asked to predict and where it looks. Each fastener is treated as a fixed set of spike positions, and for every position the model decides whether a spike is present and, only if one is, whether it is tight or loose. Because spikes are small and often shadowed by the rail, a real-time detector first finds the fastener, and a second network examines a crop from the full-resolution image rather than the downsampled frame. The two stages share only the fastener location, so any detector can be combined with any classification network. On field images from a camera trolley, cropping improved tightness classification for all six networks tested under identical training, and the best model judged the tightness state of 87% of spike positions correctly despite only 260 training images with uneven lighting. An inspection run thus yields a list of individual loose spikes for a track crew to re-drive, and the approach could extend to other track components made up of fixed parts.

[Download preprint (PDF)](/files/zhang2026fastener.pdf)

*This work has been submitted to the IEEE for possible publication. Copyright may be transferred without notice, after which this version may no longer be accessible.*
