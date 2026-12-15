---
layout: default
title: Wind Turbine Design Project
image: /wind-turbine-design.png
permalink: /projects/wind-turbine-design/
---

<style>
.turbine {max-width: 960px; margin: 2rem auto 4rem; color:#293833; line-height:1.65; text-align:left}
.turbine h1,.turbine h2 {color:#203e35; text-align:left; line-height:1.15; margin:0 0 1rem}
.turbine h1 {font-size:clamp(2.1rem,5vw,3.6rem)}
.turbine h2 {font-size:1.65rem}
.turbine section {border-top:1px solid #b7c9bf; padding-top:1.6rem; margin-top:2rem}
.turbine .pair {display:grid; grid-template-columns:repeat(2,minmax(0,1fr));gap:1.4rem;align-items:center}
.turbine figure {margin:0}
.turbine img {display:block;width:100%;height:auto;background:white;border-radius:10px}
.turbine .photos img {aspect-ratio:4/3;object-fit:cover}
.turbine figcaption,.turbine .note {font-size:.93rem;color:#46574f;margin:.55rem 0 0}
.turbine .role {background:#d8e2dc;border-radius:10px;padding:1.1rem 1.4rem;margin:1.4rem 0}
.turbine .label {font-weight:700;letter-spacing:.09em;font-size:.8rem;text-transform:uppercase}
.turbine iframe {width:100%;height:76vh;border:0;margin-top:1rem}
.turbine a {color:#204d41;text-decoration:underline}
@media(max-width:720px){.turbine .pair{grid-template-columns:1fr}.turbine {margin-top:1rem}}
</style>

<article class="turbine">
<p class="label">Cornell Engineering &nbsp; / &nbsp; MAE 4272 &nbsp; / &nbsp; Fall 2026</p>
<h1>Wind Turbine Design Project</h1>
<div class="pair">
<div>
<p>Our four-person team designed, built and tested a three-blade wind turbine. We wanted to extract as much mechanical power as possible from the wind while keeping the rotor within the test equipment’s speed and torque limits.</p>
<p>Each blade had to fit a one-inch-radius hub and could extend only six inches from root to tip. To improve performance within that space, we varied <strong>blade width and angle</strong> from root to tip.</p>
</div>
<figure><img src="{{ '/wind-turbine-design.png' | relative_url }}" alt="CAD model of the curved blade and its rectangular hub attachment"><figcaption>Final blade geometry with the mounting block at the root.</figcaption></figure>
</div>
<p class="role"><strong>My contribution</strong><br>I opened our team’s design presentation and explained how the expected wind speeds, blade dimensions and structural limits shaped our design goals.</p>

<section>
<h2>Choosing among 225 blade designs</h2>
<p>We kept the NACA 4412 airfoil and used MATLAB to compare 15 taper settings with 15 pitch offsets at 8 m/s. Taper controls how quickly the blade narrows toward the tip. Pitch changes the angle at which the blade meets the airflow.</p>
<div class="pair">
<figure><a href="{{ '/rotor-sweep.png' | relative_url }}"><img src="{{ '/rotor-sweep.png' | relative_url }}" alt="Predicted peak power across blade taper and pitch settings, with the highest values near a small pitch offset"></a><figcaption>Predicted peak power for designs that passed the screening checks. Yellow indicates higher power.</figcaption></figure>
<div><p>Wider blades could capture more power, but some designs exceeded the brake’s torque capacity. Too little pitch offset could let the unloaded rotor spin faster than 3,500 RPM.</p>
<p>We selected a taper rate of 15.71 m<sup>−1</sup> and a pitch offset of 2.1°. The model predicted about <strong>5.1 W at 1,505 RPM</strong>, below the 2,000 RPM operating limit.</p></div>
</div>
</section>

<section>
<h2>Testing in the wind tunnel</h2>
<p>We tested the rotor at 4, 5, 6 and 8 m/s. At each wind speed, we varied the braking torque and recorded the rotor speed once it stabilized. We multiplied torque by angular speed to calculate shaft power and used three measurements per condition to estimate the average and variation.</p>
<div class="pair photos">
<figure><img loading="lazy" src="{{ '/rotor-rig.jpg' | relative_url }}" alt="Side view of the torque brake inside its clear housing in the wind tunnel"><figcaption>Torque brake and shaft inside the tunnel.</figcaption></figure>
<figure><img loading="lazy" src="{{ '/rotor-shaft.jpg' | relative_url }}" alt="Close-up of the flexible coupling between two sections of the test shaft"><figcaption>Flexible coupling that transmits torque to the brake.</figcaption></figure>
</div>
<p class="note">These equipment photos come from an earlier lab in the same course. The final blade is shown in the CAD model above.</p>
</section>

<section>
<h2>Where the model missed the mark</h2>
<p>At 6 m/s, the rotor delivered <strong>0.487 W at about 1,930 RPM</strong>, just inside the operating limit. At 8 m/s, the highest measured power rose to <strong>2.046 W at 2,520 RPM</strong>. That was 60% below the predicted power and 520 RPM above the operating limit.</p>
<figure><a href="{{ '/rotor-power.png' | relative_url }}"><img loading="lazy" src="{{ '/rotor-power.png' | relative_url }}" alt="Four measured power curves. Power peaks near 1,930 RPM at 6 m/s and 2,520 RPM at 8 m/s."></a><figcaption>Measured shaft power versus rotor speed. Error bars show variation across trials. At 4 and 5 m/s, the highest readings fell at the lowest speeds tested, so we may have missed the true peaks.</figcaption></figure>
<p style="margin-top:1.4rem">Our next iteration would rank designs by the power they deliver below 2,000 RPM, giving more weight to winds near 5 m/s, the most common condition in our design brief. We would also measure drivetrain losses and check shaft alignment to investigate the gap between predicted and measured power.</p>
</section>

<section>
<h2>Full engineering report</h2>
<p><a href="{{ '/wind-turbine-design.pdf' | relative_url }}">Open the 10-page report (PDF)</a></p>
<iframe loading="lazy" title="Wind Turbine Design Project final report" src="{{ '/wind-turbine-design.pdf' | relative_url }}"></iframe>
<p><a href="{{ '/projects/' | relative_url }}">Back to Projects</a></p>
</section>
</article>
