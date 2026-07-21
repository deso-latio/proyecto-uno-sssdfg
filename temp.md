### Methods

- The representation of the global weather state, X, consists of six surface variables and six atmospheric variables at 13 vertical pressure levels (Extended Data Table 1) on an equiangular 0.25° latitude–longitude grid. 
   - Extended Data Table 1에서, 다른 건 알겠는데, type, role이 뭘 의미하는지를 알아보자.
   - X는 6 surface variables, 6 atmospheric variables로 이루어진다 했었다. 그럼 type이 single인 게 surface에 대응된다는 건가?
   - ENS는 100여 개의 기상학 변수들을 예측한다. 그런데 GenCast는 12개만 예측하는 건가?
   - 그리고 13 vertical pressure levels가 정확히 무슨 뜻인가?

---

- The forecast horizon is 15 days, with 12 h between successive steps t and t + 1, so T = 30. We train GenCast using analysis for X, which represents the best estimate of the weather state, inferred from observations.
   - "train". 정확히 무슨 과정인지 이해해야 한다. 지금 아는 대로라면, residual에 noise를 첨가한 뒤 원본 residual로 돌려놓으라는 훈련을 시킨다, 그래서 residual이 어떻게 생겨야 하는지를 학습한다... 라고 알고 있다. 그러나 이게 아닌, 정확한 이해가 필요하다.
   - 저 analysis of X는 "griund truth"로 작용하며, 이는 ENS reanalysis data(ERA5)를 사용한다. 이해가 정확한지 확인.

---

- GenCast is implemented as a conditional diffusion model,
   - 왜 conditional?

---

- A future atmospheric state, Xt+1, is produced by iteratively refining a candidate state initialized as pure noise, t0+1 Z , conditioned on the previous two atmospheric states (Xt, Xt−1). The blue box in Fig. 1 shows how the first forecast step is generated from the initial conditions and how the full trajectory, X1:T, is generated autoregressively. Because each time step in a forecast is initialized with noise ( t0+1 Z ), the process can be repeated with different noise samples to generate an ensemble of trajectories. See Methods for further details of the sampling process.
   - 이걸 설명할 때... 더 ML의 방식대로 이해하고, 대답해야 한다. 발표 때도 condition이니 뭐니가 어떻게 되냐는 질문은 나왔었다.
   - 정확히 이해하자.

---

- At each stage of the iterative refinement process, GenCast makes use of a denoiser neural network, which is trained to remove noise artificially added to atmospheric states using the loss function described in the Methods. The architecture of the denoiser comprises an encoder, processor and decoder. The encoder component maps a noisy target state n t+1 Z , as well as the conditioning (Xt, Xt−1), from the equiangular 0.25° latitude–longitude grid to an internal learned representation defined on a six-times-refined icosahedral mesh. The processor component is a graph transformer in which each node attends to its k-hop neighbourhood on the mesh. The decoder component maps from the internal mesh representation back to a denoised target state, defined on the grid.
   - 정확한 이해.
   - 이 문단에 있는 내용은 다음과 같다.
     1. GenCast의 "정제" 원리.
     2. "denoiser neural network"이 쓰인다는 사실.
     3. "denoiser neural network"의 훈련 방식.
     4. "denoiser neural network"의 구조(encoder, processor, decoder)
     5. encoder의 역할
        1. "mapping"; 무엇을, 어떻게 한다는 뜻인가?
        2. "conditioning from earth grid to icosahedral mesh" - 무엇을 옮긴다는 뜻인가? grid는 뭐 지구를 모델링한 것이겠지. 그런데 저 "internal learned representation defined on a six-times-refined icosahedral mesh"는 뭔가?
      6. processor가 "graph transformer"라는 것.
      7. "graph transformer in which each node attends to its k-hop neighbourhood on the mesh"; 배경지식의 부족으로, 이건 통째로 뭔 소린지 모르겠다. Graph를 직접 다뤄본 적도 없고, k-hop이 뭔지도... 그러니까 이 graph의 node들은 이 icosahedral mesh 위에 있는 거겠지?... 그런데 이 mesh는 뭐지?...
          1. 지구를 0.25도마다 하나씩 있는 선으로 나눈다고 했었다. 위도선과 경도선이 만나는 곳마다 생기는 격자점(약 1400*700개)들 각각을 20면체 mesh로 만든다는 뜻인가?
          2. 이 mesh(그물)는... 각 점이 20면체로 이루어져 있으며, 그 점이 약 1400 *700개 있는 구형으로 생긴건가?
          3.  graph transformer는 processor component라 했다. 무슨 계산을 한다는 뜻인 것 같은데, 정확히 무슨 역할을 가지는 것일까? 내 기억으로는, graph transformer가 무슨 예측값을 내놓으면(mesh 상의) ODE solver로 그걸 푼다(grid 상의)고 했었는데... 정확한 작동 방식을 알아야 한다.
      8. "The decoder component maps from the internal mesh representation back to a denoised target state, defined on the grid."
          1. 그러니까 20면체 그물로 옮겼던 걸 다시 지구 위도/경도 grid로 옮긴다는 뜻?
          2. 저 denoised target state는... processor가 graph transformer라 했으니, graph transformer가 계산한 건가?... 저번에 읽었던 때에는 무슨 ODE solver가 들어간댔는데?

---

- " ERA5 (fifth generation ECMWF reanalysis) reanalysis dataset. Reanalysis provides a reconstruction of past weather by computing analysis for historical dates and times."
    - 왜 굳이 reanalysis? Reanalysis는 정확히 무슨 과정인가? ERA5에 대해서도 이해는 하자.

---

- "ENS contains 50 perturbed ensemble members, so we used 50-member GenCast ensembles to perform all evaluations"
  - 그러니까 GenCast는 50개의 샘플을 만든 뒤 합쳐서 결과를 내놓는다는 게 맞나? 그리고 이 "합친다"의 원리도 알아야겠다.

---

- "The public TIGGE archive only makes all 50 ENS ensemble members available for surface variables and for atmospheric variables at eight pressure levels in the troposphere. So these are the variables and levels we compare models on."
  - ...음 이건 영어 실력의 문제도 섞여있는데, 그러니까 TIGGE archive를 써야만 50개의 ensamble member를 만들 수 있다고? 아니면 내가 ensemble의 과정을 오해하고 있나? Archive는 일종의 데이터셋일 뿐이고, ensemble은 그냥 50개 만든 다음에 어떻게 합치는 걸 ensemble이라 하는 거 아닌가? 이게 맞다면 archive는 샘플을 만들 수 있는지 없는지만 관여하지, 일단 만들 수 있다면 샘플을 50개를 뽑든 500개를 뽑든 상관없는 거 아닌가? initial noise만 다른 반복 작업이니까?... ensemble member를 몇개 반복적으로 만들 수 있는지가 왜 데이터셋의 종류에 구애받지?

---

- "We also develop a deterministic 12 h step forecast model using the GenCast architecture, to serve as a strong ML baseline and an ablation of the role of diffusion. We used this model to generate ensemble forecasts (denoted as GenCast-Perturbed) by initializing it using ERA5 analysis perturbed by Gaussian Process noise; full details are in Supplementary Information section A.4."
  - 저번에는 들여다보지 않았는데, GenCast-pertubed의 원리도 이해해야 한다. 딱히 쓸모없다는 결론으로 귀결된 것 같긴 하지만.

---

- "For a fair comparison of models, we evaluate each model against its corresponding best-estimate analysis, following established practice. We thus evaluate the operational forecasts of ECMWF against HRES-fc030 (a dataset comprising the initial conditions used for the HRES deterministic forecast of ECMWF), and we evaluate ML models that were trained and initialized using ERA5, against ERA5."
  - 뭔가 해석이 안 된다.
  - ECMWF의 operational forecast"s"라고? 그냥 ENS 하나만 눈하는 거 아니였나?
  - 그리고 HRES가 뭐지?
  - ENS는 확률을 계산한댔는데. 그리고 저 HRES-fc030이라는 건 "deterministic forecast"의 초기조건이라 하고...
  - 그러니까 정리하자면... ECMWF에서 HRES라는 deterministic 모델을 운영하고, 그거의 초기조건으로 HRES-fc030이라는 걸 쓴다고? 그리고 이 HRES-fc030이라는 걸 현재 ECMWF의 예보들의 대조군으로 놔둔다?... 그런데 ENS는 확률을 예측한다고 했는데. 뭐지? ENS를 비교하는 게 아니고 다른 것들을 비교한다는 뜻인가?... 아니 왜? deterministic model은 관심 없는 논문 아니였나?
  - 일단 ERA5로 훈련한 걸 ERA5와 비교한다는 건 알겠는데. Ground truth로 쓴다는 거겠지.

---

- "We follow a standard verification practice in evaluating emsemble forecasts"
  - standard verification practice가 뭔지도 알아야겠다.

---

- "Both MLWP and NWP can be improved by post-processing methods."
  - 이것까지 자세히 알 필요는 없겠다.
  - 다만 어떤 것들이 있는지 정도만 살펴보자.

---

### Results

- "CRPS is a standard measure of skill of a probabilistic forecast. It measures how well the marginal distributions of the forecasts represent the ground truth, and it is minimized."
  - 기억: 확률적 예보의 평가지표는 CRPS.
  - 그런데 P < 0.05라는 건 뭘 의미하는 건가?... 그러니까, 정확히 의문인 건, 저 P가 뭐지?

- "We also compared the root mean squared error (RMSE) of the ensemble means of GenCast and ENS. The ensemble-mean RMSE measures how closely the mean of an ensemble of forecasts matches ground truth. Although RMSE is a common metric for deterministic forecasts, it does not account for uncertainty, which is central to probabilistic verification."
  - 기억: deterministic model은 역시 RMSE로 평가한다. 물론 이 RMSE로 평가한다는 게 정확히 뭔지 나는 모르지만. 뭐 각 격자점마다 ground truth와 값의 차의 절댓값을 재고, 그 총합을 보는 거겠지?

- "For a probabilistic forecast to be useful, it should be well-calibrated: it should know when it may be wrong and have confidence when it is likely to be right."
  - calibration? 뭐지? 저번에는 안 봤던건데.
  - spread/skill ratios와 rank histograms가 평가 척도라고 한다. 뭐지, 이 둘은?

- "Well-calibrated probabilistic forecasts exhibit uncertainty (as measured by ensemble spread), which is commensurate on average with the size of their errors. The degree to which this relationship holds can be quantified by the spread/skill ratio."
  - 일단 해석이 안 된다. 그러니까 잘 calibrate된 forecast들은 불확실성이... 뭐? 어떻게 되는 거라고? 
  - 그리고 overconfidence, underconfidence가 뭐지?

- "Similarly, the members of an ideal ensemble forecast should be indistinguishable from ground truth values. Deviations from this property on average can be diagnosed using rank histograms."
  - 그러니까 격자의 각 점들에는 surface 6개, atmospheric 6개의 variable들이 있을거고, 점은 1400*700개 정도 있는데, 그 각 점에서 ground truth와 forecst의 variable 값을 비교한다는 게 맞겠지? 뭐 이를 테면, RMSE와 비슷한 건가?

- "Brier skill scores - a standard metric for evaluating probabilistic forecasts of binary events"
  - binary events? 뭐지 그게?
  - 이 Brier scores라는 건 대략 어떤 거지?
  - 그리고 나중에 이 Brier scores가 뭔가를 잘 못 캐치해서 REV(relative economic value)를 쓴다는데, 이건 뭐지? 또 둘의 차이는?

- "Physical constraints impose spatiotemporal dependency structure on the joint distribution of weather. For example, we know a cyclone will be a spatially local phenomenon following a single trajectory, even though its exact path may be uncertain. These spatiotemporal dependencies influence the distribution of derived quantities that are important for applications, such as cyclone tracks, or the total wind power across a specific set of wind farms. For example, the variance of the total wind power output from a set of wind farms increases when positive correlation between their wind speeds increases. It is thus important that a weather model captures these dependencies in its predictive joint distribution."
  - 해석도 안 되고 이해도 안 된다. 뭐... 시공간 의존성? 진짜 모르겠다. 일단 이게 무슨 말인지를 알아야 한다.
  - Neighborhood verification이라는 게 이거의 척도인 거 같다. 이것도 알아봐라. 이 Neighborhood verification이 뭐지?
  - 그리고 regional wind power forecasting, tropical cyclone tracking도 이거의 척도인거 같다. 


---

- 이걸 작성하는 데 걸린 총 소요 시간: 2시간 30분