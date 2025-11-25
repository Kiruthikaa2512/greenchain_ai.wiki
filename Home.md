<html>
<body>
<!--StartFragment--><h1 data-start="642" data-end="700"><strong data-start="644" data-end="700">GreenChain-AI: Sustainable Supply Chain Intelligence</strong></h1>
<p data-start="702" data-end="1035">GreenChain-AI is a unified sustainability analytics system built to help organizations reduce environmental impact across transportation, forecasting, suppliers, and warehouse operations.<br data-start="889" data-end="892">
The platform computes a <strong data-start="916" data-end="948">Sustainability Index (0–100)</strong> based on emissions, waste, supplier ESG performance, and warehouse energy consumption.</p>
<p data-start="1037" data-end="1178">This guide explains <strong data-start="1057" data-end="1178">how the system works, how to use each module, what each button does, and the internal logic behind every calculation.</strong></p>
<hr data-start="1180" data-end="1183">
<h1 data-start="1185" data-end="1213"><strong data-start="1187" data-end="1213">1. System Architecture</strong></h1>
<p data-start="1215" data-end="1257">Below is the detailed system flow diagram:</p>
<pre class="overflow-visible!" data-start="1259" data-end="2240"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart TD

subgraph User Inputs
    A1[Route CSV / Delivery Stops]
    A2[Demand CSV / Safety Stock]
    A3[Supplier CSV / Weight Config]
    A4[Warehouse CSV / Ops Settings]
end

subgraph Validation Layer
    V1[CSV Validator]
    V2[Sample Data Fallback]
end

subgraph Module Engines
    M1[Transport Engine&lt;br&gt;• Route Optimizer&lt;br&gt;• Distance Calculator&lt;br&gt;• Emissions Model]
    M2[Forecast Engine&lt;br&gt;• Linear Regression&lt;br&gt;• Overstock Model]
    M3[Supplier Engine&lt;br&gt;• Weighted Scoring&lt;br&gt;• Radar Data Preparer]
    M4[Energy Engine&lt;br&gt;• Energy kWh Formula&lt;br&gt;• Optimization Scenario]
end

subgraph Scoring Layer
    S1[Score Normalizer (0–100)]
    S2[Weighted Aggregator]
end

subgraph Index Engine
    I1[Compute Final Sustainability Index]
end

subgraph Output Layer
    O1[Visual Charts]
    O2[KPIs &amp; Metrics]
    O3[PDF Sustainability Report]
end

User Inputs --&gt; Validation Layer --&gt; Module Engines --&gt; Scoring Layer --&gt; Index Engine --&gt; Output Layer
</span></code></div></div></pre>
<hr data-start="2242" data-end="2245">
<h1 data-start="2247" data-end="2301"><strong data-start="2249" data-end="2299">2. How to Use GreenChain-AI (Full Walkthrough)</strong></h1>
<p data-start="2302" data-end="2445">This section provides the <strong data-start="2328" data-end="2357">complete end-to-end steps</strong> explaining <strong data-start="2369" data-end="2385">every button</strong>, <strong data-start="2387" data-end="2402">every input</strong>, and <strong data-start="2408" data-end="2433">how the system reacts</strong> internally.</p>
<hr data-start="2447" data-end="2450">
<h2 data-start="2452" data-end="2488"><strong data-start="2455" data-end="2488">STEP 1 — Open the Application</strong></h2>
<p data-start="2489" data-end="2547">When the app loads, you will see four collapsible modules:</p>
<ol data-start="2549" data-end="2667">
<li data-start="2549" data-end="2578">
<p data-start="2552" data-end="2578">Transportation &amp; Routing</p>
</li>
<li data-start="2579" data-end="2610">
<p data-start="2582" data-end="2610">Demand &amp; Waste Forecasting</p>
</li>
<li data-start="2611" data-end="2639">
<p data-start="2614" data-end="2639">Supplier Sustainability</p>
</li>
<li data-start="2640" data-end="2667">
<p data-start="2643" data-end="2667">Warehouse Energy &amp; Ops</p>
</li>
</ol>
<p data-start="2669" data-end="2795">At the bottom you will see the <strong data-start="2700" data-end="2732">Unified Sustainability Index</strong>, which updates automatically as you interact with each module.</p>
<hr data-start="2797" data-end="2800">
<h2 data-start="2802" data-end="2849"><strong data-start="2805" data-end="2849">STEP 2 — Transportation &amp; Routing Module</strong></h2>
<h3 data-start="2851" data-end="2885"><strong data-start="2855" data-end="2885">Buttons &amp; Inputs Explained</strong></h3>
<h4 data-start="2887" data-end="2915"><strong data-start="2892" data-end="2915">1. Upload Route CSV</strong></h4>
<ul data-start="2916" data-end="3137">
<li data-start="2916" data-end="2980">
<p data-start="2918" data-end="2980">Expected columns:<br data-start="2935" data-end="2938">
<code data-start="2940" data-end="2980">location, latitude, longitude, drop_kg</code></p>
</li>
<li data-start="2981" data-end="3137">
<p data-start="2983" data-end="2998">If the file is:</p>
<ul data-start="3001" data-end="3137">
<li data-start="3001" data-end="3033">
<p data-start="3003" data-end="3033"><strong data-start="3003" data-end="3012">Valid</strong> → Your data is used.</p>
</li>
<li data-start="3036" data-end="3082">
<p data-start="3038" data-end="3082"><strong data-start="3038" data-end="3057">Missing columns</strong> → Missing values filled.</p>
</li>
<li data-start="3085" data-end="3137">
<p data-start="3087" data-end="3137"><strong data-start="3087" data-end="3098">Invalid</strong> → Sample data generated automatically.</p>
</li>
</ul>
</li>
</ul>
<h4 data-start="3139" data-end="3175"><strong data-start="3144" data-end="3175">2. Number of stops (slider)</strong></h4>
<ul data-start="3176" data-end="3278">
<li data-start="3176" data-end="3216">
<p data-start="3178" data-end="3216">Only used when <strong data-start="3193" data-end="3215">no CSV is uploaded</strong>.</p>
</li>
<li data-start="3217" data-end="3278">
<p data-start="3219" data-end="3278">Generates realistic latitude/longitude and drop quantities.</p>
</li>
</ul>
<h4 data-start="3280" data-end="3313"><strong data-start="3285" data-end="3313">3. Vehicle Type Dropdown</strong></h4>
<p data-start="3314" data-end="3329">Choose between:</p>
<ul data-start="3330" data-end="3377">
<li data-start="3330" data-end="3340">
<p data-start="3332" data-end="3340">Diesel</p>
</li>
<li data-start="3341" data-end="3353">
<p data-start="3343" data-end="3353">Gasoline</p>
</li>
<li data-start="3354" data-end="3364">
<p data-start="3356" data-end="3364">Hybrid</p>
</li>
<li data-start="3365" data-end="3377">
<p data-start="3367" data-end="3377">Electric</p>
</li>
</ul>
<p data-start="3379" data-end="3482"><strong data-start="3379" data-end="3399">System reaction:</strong><br data-start="3399" data-end="3402">
The emissions are recalculated instantly based on the vehicle’s emission factor.</p>
<h4 data-start="3484" data-end="3528"><strong data-start="3489" data-end="3528">4. Load Utilization Slider (0–100%)</strong></h4>
<p data-start="3529" data-end="3562">Controls how full the vehicle is.</p>
<p data-start="3564" data-end="3581">Internal effects:</p>
<ul data-start="3582" data-end="3669">
<li data-start="3582" data-end="3643">
<p data-start="3584" data-end="3643">Higher utilization = lower emissions per kilogram delivered</p>
</li>
<li data-start="3644" data-end="3669">
<p data-start="3646" data-end="3669">Score recalculates live</p>
</li>
</ul>
<hr data-start="3671" data-end="3674">
<h2 data-start="3676" data-end="3725"><strong data-start="3679" data-end="3725">STEP 3 — Demand &amp; Waste Forecasting Module</strong></h2>
<h3 data-start="3727" data-end="3751"><strong data-start="3731" data-end="3751">Buttons &amp; Inputs</strong></h3>
<h4 data-start="3753" data-end="3782"><strong data-start="3758" data-end="3782">1. Upload Demand CSV</strong></h4>
<p data-start="3783" data-end="3817">Expected columns:<br data-start="3800" data-end="3803">
<code data-start="3803" data-end="3817">date, demand</code></p>
<p data-start="3819" data-end="3853">If the file is missing or invalid:</p>
<ul data-start="3854" data-end="3914">
<li data-start="3854" data-end="3914">
<p data-start="3856" data-end="3914">System generates 12 months of synthetic historical demand.</p>
</li>
</ul>
<h4 data-start="3916" data-end="3951"><strong data-start="3921" data-end="3951">2. Choose historical range</strong></h4>
<ul data-start="3952" data-end="4027">
<li data-start="3952" data-end="4027">
<p data-start="3954" data-end="4027">Allows user to select how much past data to consider (3, 6, 9, 12 months)</p>
</li>
</ul>
<h4 data-start="4029" data-end="4057"><strong data-start="4034" data-end="4057">3. Forecast horizon</strong></h4>
<ul data-start="4058" data-end="4122">
<li data-start="4058" data-end="4122">
<p data-start="4060" data-end="4122">Select how far into the future to project demand (1–12 months)</p>
</li>
</ul>
<h4 data-start="4124" data-end="4166"><strong data-start="4129" data-end="4166">4. Safety stock percentage slider</strong></h4>
<p data-start="4167" data-end="4198">Controls overproduction buffer.</p>
<p data-start="4200" data-end="4218">Internal reaction:</p>
<ul data-start="4219" data-end="4280">
<li data-start="4219" data-end="4280">
<p data-start="4221" data-end="4280">Higher buffer → more overstock → lower sustainability score</p>
</li>
</ul>
<hr data-start="4282" data-end="4285">
<h2 data-start="4287" data-end="4333"><strong data-start="4290" data-end="4333">STEP 4 — Supplier Sustainability Module</strong></h2>
<h3 data-start="4335" data-end="4359"><strong data-start="4339" data-end="4359">Buttons &amp; Inputs</strong></h3>
<h4 data-start="4361" data-end="4392"><strong data-start="4366" data-end="4392">1. Upload Supplier CSV</strong></h4>
<p data-start="4393" data-end="4450">Expected columns:<br data-start="4410" data-end="4413">
<code data-start="4413" data-end="4450">on_time, esg, quality, transparency</code></p>
<ul data-start="4452" data-end="4549">
<li data-start="4452" data-end="4501">
<p data-start="4454" data-end="4501">If any column missing → fallback to sample data</p>
</li>
<li data-start="4502" data-end="4549">
<p data-start="4504" data-end="4549">If fully valid → supplier table used directly</p>
</li>
</ul>
<h4 data-start="4551" data-end="4589"><strong data-start="4556" data-end="4589">2. Weight Sliders (4 sliders)</strong></h4>
<p data-start="4590" data-end="4622">Allows adjusting importance for:</p>
<ul data-start="4624" data-end="4689">
<li data-start="4624" data-end="4644">
<p data-start="4626" data-end="4644">On-time delivery</p>
</li>
<li data-start="4645" data-end="4652">
<p data-start="4647" data-end="4652">ESG</p>
</li>
<li data-start="4653" data-end="4672">
<p data-start="4655" data-end="4672">Product quality</p>
</li>
<li data-start="4673" data-end="4689">
<p data-start="4675" data-end="4689">Transparency</p>
</li>
</ul>
<p data-start="4691" data-end="4785"><strong data-start="4691" data-end="4711">System reaction:</strong><br data-start="4711" data-end="4714">
Weights auto-normalize (sum = 1).<br data-start="4747" data-end="4750">
Supplier scores update immediately.</p>
<h4 data-start="4787" data-end="4816"><strong data-start="4792" data-end="4816">3. Supplier Selector</strong></h4>
<p data-start="4817" data-end="4860">Displays radar chart for selected supplier.</p>
<hr data-start="4862" data-end="4865">
<h2 data-start="4867" data-end="4912"><strong data-start="4870" data-end="4912">STEP 5 — Warehouse Energy &amp; Ops Module</strong></h2>
<h3 data-start="4914" data-end="4938"><strong data-start="4918" data-end="4938">Buttons &amp; Inputs</strong></h3>
<h4 data-start="4940" data-end="4983"><strong data-start="4945" data-end="4983">1. Upload Warehouse CSV (optional)</strong></h4>
<p data-start="4984" data-end="5046">If uploaded → used directly.<br data-start="5012" data-end="5015">
If not → manual inputs applied.</p>
<h4 data-start="5048" data-end="5067">Manual inputs:</h4>
<ul data-start="5068" data-end="5160">
<li data-start="5068" data-end="5086">
<p data-start="5070" data-end="5086">Warehouse area</p>
</li>
<li data-start="5087" data-end="5112">
<p data-start="5089" data-end="5112">Daily operating hours</p>
</li>
<li data-start="5113" data-end="5136">
<p data-start="5115" data-end="5136">% refrigerated area</p>
</li>
<li data-start="5137" data-end="5160">
<p data-start="5139" data-end="5160">Number of forklifts</p>
</li>
</ul>
<p data-start="5162" data-end="5179">Internal effects:</p>
<ul data-start="5180" data-end="5301">
<li data-start="5180" data-end="5209">
<p data-start="5182" data-end="5209">Updates energy estimation</p>
</li>
<li data-start="5210" data-end="5258">
<p data-start="5212" data-end="5258">Generates “optimized scenario” automatically</p>
</li>
<li data-start="5259" data-end="5301">
<p data-start="5261" data-end="5301">Updates warehouse sustainability score</p>
</li>
</ul>
<hr data-start="5303" data-end="5306">
<h2 data-start="5308" data-end="5354"><strong data-start="5311" data-end="5354">STEP 6 — Generate Sustainability Report</strong></h2>
<p data-start="5355" data-end="5395">Click <strong data-start="5361" data-end="5384">Download PDF Report</strong> to export:</p>
<ul data-start="5397" data-end="5547">
<li data-start="5397" data-end="5429">
<p data-start="5399" data-end="5429">Overall Sustainability Index</p>
</li>
<li data-start="5430" data-end="5451">
<p data-start="5432" data-end="5451">All module scores</p>
</li>
<li data-start="5452" data-end="5478">
<p data-start="5454" data-end="5478">Emissions calculations</p>
</li>
<li data-start="5479" data-end="5497">
<p data-start="5481" data-end="5497">Waste forecast</p>
</li>
<li data-start="5498" data-end="5518">
<p data-start="5500" data-end="5518">Supplier ratings</p>
</li>
<li data-start="5519" data-end="5547">
<p data-start="5521" data-end="5547">Warehouse energy summary</p>
</li>
</ul>
<p data-start="5549" data-end="5558">Used for:</p>
<ul data-start="5559" data-end="5628">
<li data-start="5559" data-end="5581">
<p data-start="5561" data-end="5581">Internal reporting</p>
</li>
<li data-start="5582" data-end="5597">
<p data-start="5584" data-end="5597">ESG reviews</p>
</li>
<li data-start="5598" data-end="5628">
<p data-start="5600" data-end="5628">Hackathon submission files</p>
</li>
</ul>
<hr data-start="5630" data-end="5633">
<h1 data-start="5635" data-end="5686"><strong data-start="5637" data-end="5686">3. Transportation &amp; Routing Module (Detailed)</strong></h1>
<h3 data-start="5688" data-end="5727"><strong data-start="5692" data-end="5727">Internal Chain Reaction Diagram</strong></h3>
<pre class="overflow-visible!" data-start="5729" data-end="5974"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
A[User Route Input] --&gt; B[Route Optimizer]
B --&gt; C[Distance Calculator]
C --&gt; D[Vehicle Emission Model]
D --&gt; E[Normalize to Score (0–100)]
E --&gt; F[Update Transport Score]
F --&gt; G[Recompute Final Sustainability Index]
</span></code></div></div></pre>
<h3 data-start="5976" data-end="5991"><strong data-start="5980" data-end="5991">Outputs</strong></h3>
<ul data-start="5992" data-end="6141">
<li data-start="5992" data-end="6016">
<p data-start="5994" data-end="6016">Total route distance</p>
</li>
<li data-start="6017" data-end="6049">
<p data-start="6019" data-end="6049">Emissions for chosen vehicle</p>
</li>
<li data-start="6050" data-end="6088">
<p data-start="6052" data-end="6088">Emissions saved vs Diesel baseline</p>
</li>
<li data-start="6089" data-end="6113">
<p data-start="6091" data-end="6113">Bar chart comparison</p>
</li>
<li data-start="6114" data-end="6141">
<p data-start="6116" data-end="6141">Transport score (0–100)</p>
</li>
</ul>
<hr data-start="6143" data-end="6146">
<h1 data-start="6148" data-end="6201"><strong data-start="6150" data-end="6201">4. Demand &amp; Waste Forecasting Module (Detailed)</strong></h1>
<h3 data-start="6203" data-end="6242"><strong data-start="6207" data-end="6242">Internal Chain Reaction Diagram</strong></h3>
<pre class="overflow-visible!" data-start="6244" data-end="6513"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
A[Demand CSV or Synthetic] --&gt; B[Time Series Cleaning]
B --&gt; C[Linear Regression]
C --&gt; D[Demand Forecast]
D --&gt; E[Planned Qty vs Forecast]
E --&gt; F[Overstock Estimation]
F --&gt; G[Waste Score Normalization]
G --&gt; H[Update Sustainability Index]
</span></code></div></div></pre>
<h3 data-start="6515" data-end="6530"><strong data-start="6519" data-end="6530">Outputs</strong></h3>
<ul data-start="6531" data-end="6652">
<li data-start="6531" data-end="6558">
<p data-start="6533" data-end="6558">Historical demand chart</p>
</li>
<li data-start="6559" data-end="6577">
<p data-start="6561" data-end="6577">Forecast chart</p>
</li>
<li data-start="6578" data-end="6598">
<p data-start="6580" data-end="6598">Planned quantity</p>
</li>
<li data-start="6599" data-end="6621">
<p data-start="6601" data-end="6621">Overstock estimate</p>
</li>
<li data-start="6622" data-end="6652">
<p data-start="6624" data-end="6652">Waste sustainability score</p>
</li>
</ul>
<hr data-start="6654" data-end="6657">
<h1 data-start="6659" data-end="6709"><strong data-start="6661" data-end="6709">5. Supplier Sustainability Module (Detailed)</strong></h1>
<h3 data-start="6711" data-end="6750"><strong data-start="6715" data-end="6750">Internal Chain Reaction Diagram</strong></h3>
<pre class="overflow-visible!" data-start="6752" data-end="6991"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
A[Supplier CSV] --&gt; B[Normalize 4 Parameters]
B --&gt; C[Apply User Weights]
C --&gt; D[Composite Supplier Score]
D --&gt; E[Radar Chart Generator]
E --&gt; F[Supplier Score Aggregation]
F --&gt; G[Update Sustainability Index]
</span></code></div></div></pre>
<h3 data-start="6993" data-end="7008"><strong data-start="6997" data-end="7008">Outputs</strong></h3>
<ul data-start="7009" data-end="7114">
<li data-start="7009" data-end="7027">
<p data-start="7011" data-end="7027">Supplier table</p>
</li>
<li data-start="7028" data-end="7064">
<p data-start="7030" data-end="7064">Weighted score for each supplier</p>
</li>
<li data-start="7065" data-end="7080">
<p data-start="7067" data-end="7080">Radar chart</p>
</li>
<li data-start="7081" data-end="7114">
<p data-start="7083" data-end="7114">Supplier sustainability score</p>
</li>
</ul>
<hr data-start="7116" data-end="7119">
<h1 data-start="7121" data-end="7170"><strong data-start="7123" data-end="7170">6. Warehouse Energy &amp; Ops Module (Detailed)</strong></h1>
<h3 data-start="7172" data-end="7211"><strong data-start="7176" data-end="7211">Internal Chain Reaction Diagram</strong></h3>
<pre class="overflow-visible!" data-start="7213" data-end="7428"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
A[Warehouse Inputs] --&gt; B[kWh Calculator]
B --&gt; C[Optimization Scenario Generator]
C --&gt; D[Energy Score Normalization]
D --&gt; E[Update Warehouse Score]
E --&gt; F[Update Sustainability Index]
</span></code></div></div></pre>
<h3 data-start="7430" data-end="7445"><strong data-start="7434" data-end="7445">Outputs</strong></h3>
<ul data-start="7446" data-end="7561">
<li data-start="7446" data-end="7484">
<p data-start="7448" data-end="7484">Estimated daily energy consumption</p>
</li>
<li data-start="7485" data-end="7507">
<p data-start="7487" data-end="7507">Optimized scenario</p>
</li>
<li data-start="7508" data-end="7526">
<p data-start="7510" data-end="7526">Energy savings</p>
</li>
<li data-start="7527" data-end="7561">
<p data-start="7529" data-end="7561">Warehouse sustainability score</p>
</li>
</ul>
<hr data-start="7563" data-end="7566">
<h1 data-start="7568" data-end="7605"><strong data-start="7570" data-end="7605">7. Unified Sustainability Index</strong></h1>
<p data-start="7607" data-end="7627">Weight distribution:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Module | Weight
-- | --
Transportation | 30%
Waste & Forecasting | 25%
Supplier Sustainability | 25%
Warehouse Energy | 20%

</div></div>
<p data-start="7787" data-end="7795">Formula:</p>
<pre class="overflow-visible!" data-start="7796" data-end="7930"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Index = (0.30 × Transport Score)
</span><span><span class="hljs-bullet">      +</span></span><span> (0.25 × Waste Score)
</span><span><span class="hljs-bullet">      +</span></span><span> (0.25 × Supplier Score)
</span><span><span class="hljs-bullet">      +</span></span><span> (0.20 × Warehouse Score)
</span></span></code></div></div></pre>
<hr data-start="7932" data-end="7935">
<h1 data-start="7937" data-end="7959"><strong data-start="7939" data-end="7959">8. CSV Templates</strong></h1>
<h3 data-start="7961" data-end="7992"><strong data-start="7965" data-end="7992">Transportation Template</strong></h3>
<pre class="overflow-visible!" data-start="7993" data-end="8065"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>location,latitude,longitude,drop_kg
Store </span><span><span class="hljs-selector-tag">A</span></span><span>,</span><span><span class="hljs-number">40.7128</span></span><span>,-</span><span><span class="hljs-number">74.0060</span></span><span>,</span><span><span class="hljs-number">120</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="8067" data-end="8090"><strong data-start="8071" data-end="8090">Demand Template</strong></h3>
<pre class="overflow-visible!" data-start="8091" data-end="8125"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">date</span></span><span>,demand
2024-01-01,300
</span></span></code></div></div></pre>
<h3 data-start="8127" data-end="8152"><strong data-start="8131" data-end="8152">Supplier Template</strong></h3>
<pre class="overflow-visible!" data-start="8153" data-end="8220"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>supplier,on_time,esg,quality,transparency
Alpha,88,70,90,65
</span></span></code></div></div></pre>
<h3 data-start="8222" data-end="8248"><strong data-start="8226" data-end="8248">Warehouse Template</strong></h3>
<pre class="overflow-visible!" data-start="8249" data-end="8323"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>area_sqft,operating_hours,refrigerated_pct,forklifts
20000,12,30,4
</span></span></code></div></div></pre>
<hr data-start="8325" data-end="8328">
<h1 data-start="8330" data-end="8368"><strong data-start="8332" data-end="8368">9. Full User Walkthrough Summary</strong></h1>
<ol data-start="8370" data-end="8771">
<li data-start="8370" data-end="8384">
<p data-start="8373" data-end="8384">Start app</p>
</li>
<li data-start="8385" data-end="8439">
<p data-start="8388" data-end="8439">Open Transportation → upload CSV → choose vehicle</p>
</li>
<li data-start="8440" data-end="8468">
<p data-start="8443" data-end="8468">Adjust load utilization</p>
</li>
<li data-start="8469" data-end="8526">
<p data-start="8472" data-end="8526">Open Forecasting → upload CSV → set forecast horizon</p>
</li>
<li data-start="8527" data-end="8551">
<p data-start="8530" data-end="8551">Adjust safety stock</p>
</li>
<li data-start="8552" data-end="8607">
<p data-start="8555" data-end="8607">Open Supplier Module → upload CSV → adjust weights</p>
</li>
<li data-start="8608" data-end="8633">
<p data-start="8611" data-end="8633">View radar and table</p>
</li>
<li data-start="8634" data-end="8695">
<p data-start="8637" data-end="8695">Open Warehouse Module → enter area, hours, refrigeration</p>
</li>
<li data-start="8696" data-end="8731">
<p data-start="8699" data-end="8731">Download sustainability report</p>
</li>
<li data-start="8732" data-end="8771">
<p data-start="8736" data-end="8771">Review final Sustainability Index</p></li></ol><!--EndFragment-->
</body>
</html>