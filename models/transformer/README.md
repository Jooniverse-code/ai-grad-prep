# Transformer 직접 구현

*Attention Is All You Need* (Vaswani et al., 2017)의 아키텍처를 처음부터 구현합니다.
`models/attention-basics/`에서 만든 어텐션 구현을 재사용합니다.

## 진행 순서

- [ ] Multi-Head Self-Attention (재사용)
- [ ] Position-wise Feed-Forward Network
- [ ] 인코더 블록 (Attention + FFN + Residual + LayerNorm)
- [ ] 디코더 블록 (Masked Self-Attention + Cross-Attention)
- [ ] 전체 인코더-디코더 조립
- [ ] 작은 번역/시퀀스 태스크로 학습 테스트

## 참고 논문/자료

- Vaswani et al., *Attention Is All You Need*: https://arxiv.org/abs/1706.03762
- The Annotated Transformer (하버드 NLP): https://nlp.seas.harvard.edu/annotated-transformer/
