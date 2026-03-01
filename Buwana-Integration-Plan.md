<div class="p-0! px-4 text-sm leading-5 markdown prose dark:prose-invert w-full wrap-break-word dark markdown-new-styling"><p data-start="0" data-end="256">Below
 is a focused tech-spec for how HopeTurtles.org implements Buwana SSO 
(and how that fits into the overall app architecture), plus a concrete 
checklist of files and environment variables to customize for a new Node
 webapp that should mirror this setup.</p>
<hr data-start="258" data-end="261">
<h1 data-start="263" data-end="325">✅ Tech Spec: Buwana SSO + App Architecture (HopeTurtles.org)</h1>
<h2 data-start="327" data-end="356">1. High-Level Architecture</h2>
<p data-start="357" data-end="423">HopeTurtles.org is a Node.js + Express app with an MVC-ish layout:</p>
<ul data-start="424" data-end="1491">
<li data-start="424" data-end="752">
<p data-start="426" data-end="752"><strong data-start="426" data-end="444">Express server</strong> bootstraps middleware, session handling, EJS views, and API routes. Sessions are stored in <strong data-start="536" data-end="545">MySQL</strong> via <code data-start="550" data-end="573">express-mysql-session</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_ak_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="753" data-end="814">
<p data-start="755" data-end="814"><strong data-start="755" data-end="770">Controllers</strong> handle page rendering and auth/token flows.</p>
</li>
<li data-start="815" data-end="878">
<p data-start="817" data-end="878"><strong data-start="817" data-end="827">Models</strong> encapsulate database access (<code data-start="857" data-end="867">users_tb</code> in MySQL).</p>
</li>
<li data-start="879" data-end="933">
<p data-start="881" data-end="933"><strong data-start="881" data-end="896">Views (EJS)</strong> render UI (including the login CTA).</p>
</li>
<li data-start="934" data-end="1491">
<p data-start="936" data-end="1491"><strong data-start="936" data-end="952">MySQL schema</strong> centers identity around <code data-start="977" data-end="987">users_tb</code> with <code data-start="993" data-end="1004">buwana_id</code> as the primary key, tying many related tables back to that ID.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_al_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_am_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<p data-start="1493" data-end="1808">This structure is described in the 
project overview and feature list as a Node.js + Express + MySQL 
platform with Buwana SSO integration.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_an_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
<hr data-start="1810" data-end="1813">
<h2 data-start="1815" data-end="1867">2. Authentication Flow (Buwana OAuth/OIDC + PKCE)</h2>
<h3 data-start="1868" data-end="1884">Flow Summary</h3>
<ol data-start="1885" data-end="2984">
<li data-start="1885" data-end="2305">
<p data-start="1888" data-end="2305"><strong data-start="1888" data-end="1915">User hits <code data-start="1900" data-end="1913">/auth/login</code></strong> → server generates PKCE verifier/challenge, <code data-start="1960" data-end="1967">state</code>, and <code data-start="1973" data-end="1980">nonce</code>, stores them in session, then redirects to Buwana authorization URL with <code data-start="2054" data-end="2070">code_challenge</code> and <code data-start="2075" data-end="2082">state</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_ao_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="2306" data-end="2374">
<p data-start="2309" data-end="2374"><strong data-start="2309" data-end="2349">Buwana redirects to <code data-start="2331" data-end="2347">/auth/callback</code></strong> with <code data-start="2355" data-end="2361">code</code> and <code data-start="2366" data-end="2373">state</code>.</p>
</li>
<li data-start="2375" data-end="2984">
<p data-start="2378" data-end="2984">Server validates state, exchanges 
code for tokens (PKCE), verifies ID token via JWKS, then stores user 
data in MySQL and session. Finally redirects to <code data-start="2529" data-end="2541">/dashboard</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_ap_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_aq_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ol>
<h3 data-start="2986" data-end="3008">Key Auth Endpoints</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Route | Purpose
-- | --
/auth/login | Starts OAuth2 + PKCE flow (redirect to Buwana).
/auth/callback | Handles Buwana redirect, token exchange, session creation.
/auth/token | Programmatic token exchange (optional API).
/auth/userinfo | Returns current session user data.
/auth/logout | Destroys session + clears cookie.

</div></div>
<hr data-start="5237" data-end="5240">
<h2 data-start="5242" data-end="5283">3. Token Validation + Session Creation</h2>
<p data-start="5284" data-end="5314">After token exchange, the app:</p>
<ul data-start="5315" data-end="6788">
<li data-start="5315" data-end="5625">
<p data-start="5317" data-end="5625"><strong data-start="5317" data-end="5338">Verifies ID token</strong> using JWKS from <code data-start="5355" data-end="5372">BUWANA_JWKS_URI</code> and audience = <code data-start="5388" data-end="5406">BUWANA_CLIENT_ID</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b1_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="5626" data-end="5937">
<p data-start="5628" data-end="5937"><strong data-start="5628" data-end="5657">Derives numeric Buwana ID</strong> from the <code data-start="5667" data-end="5672">sub</code> claim (accepts numeric or string suffixed ID).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b2_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="5938" data-end="6479">
<p data-start="5940" data-end="6479"><strong data-start="5940" data-end="5956">Upserts user</strong> in <code data-start="5960" data-end="5970">users_tb</code> using <code data-start="5977" data-end="5988">buwana_id</code> as primary key; fills profile info from token claims if present.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b3_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b4_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="6480" data-end="6788">
<p data-start="6482" data-end="6788"><strong data-start="6482" data-end="6505">Stores session user</strong> in <code data-start="6509" data-end="6527">req.session.user</code> with <code data-start="6533" data-end="6543">buwanaId</code>, <code data-start="6545" data-end="6552">email</code>, <code data-start="6554" data-end="6560">role</code>, etc.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b5_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<hr data-start="6790" data-end="6793">
<h2 data-start="6795" data-end="6858">4. Session + Cookie Behavior (Critical for Buwana Redirects)</h2>
<ul data-start="6859" data-end="7902">
<li data-start="6859" data-end="7133">
<p data-start="6861" data-end="7133">Sessions are stored in <strong data-start="6884" data-end="6893">MySQL</strong> using <code data-start="6900" data-end="6923">express-mysql-session</code>, table auto-created on startup.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b6_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="7134" data-end="7465">
<p data-start="7136" data-end="7465">Cookies are <strong data-start="7148" data-end="7158">secure</strong>, <strong data-start="7160" data-end="7173">HTTP-only</strong>, <strong data-start="7175" data-end="7192">SameSite=None</strong>, and <strong data-start="7198" data-end="7215">domain-scoped</strong> (e.g. <code data-start="7222" data-end="7240">.hopeturtles.org</code>) to survive cross-site redirects during OAuth.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b7_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="7466" data-end="7902">
<p data-start="7468" data-end="7902">Secure cookies and <code data-start="7487" data-end="7500">trust proxy</code> are set to work behind HTTPS reverse proxies.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b8_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_b9_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<hr data-start="7904" data-end="7907">
<h2 data-start="7909" data-end="7941">5. UI / Front-End Integration</h2>
<ul data-start="7942" data-end="8716">
<li data-start="7942" data-end="8234">
<p data-start="7944" data-end="8234">Login UI is a <strong data-start="7958" data-end="7972">simple CTA</strong> linking to <code data-start="7984" data-end="7997">/auth/login</code> (no animation in codebase tied to Buwana login).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_ba_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="8235" data-end="8716">
<p data-start="8237" data-end="8716">Auth gating in middleware redirects to <code data-start="8276" data-end="8284">/login</code> for non-authenticated users (which then redirects).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bb_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bc_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<blockquote data-start="8718" data-end="9086">
<p data-start="8720" data-end="9086"><strong data-start="8720" data-end="8729">Note:</strong>
 I did not find any explicit “Buwana account animation” implementation 
in the login UI or authentication flow; the login view is plain text + 
button with a redirect CTA.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bd_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</blockquote>
<hr data-start="9088" data-end="9091">
<h1 data-start="9093" data-end="9145">✅ Checklist: What You Must Customize for a New App</h1>
<h2 data-start="9147" data-end="9196">A) Files to Copy/Adapt for the New Node Webapp</h2>
<h3 data-start="9197" data-end="9224"><strong data-start="9201" data-end="9224">Core Auth + Session</strong></h3>
<ul data-start="9225" data-end="10581">
<li data-start="9225" data-end="9487">
<p data-start="9227" data-end="9487"><code data-start="9227" data-end="9242">config/env.js</code> → update defaults and ensure all Buwana env variables exist.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_be_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="9488" data-end="9738">
<p data-start="9490" data-end="9738"><code data-start="9490" data-end="9501">server.js</code> → session cookie domain, SameSite, session store config.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bf_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="9739" data-end="10016">
<p data-start="9741" data-end="10016"><code data-start="9741" data-end="9761">routes/api/auth.js</code> → keep same routes for <code data-start="9785" data-end="9798">/auth/login</code>, <code data-start="9800" data-end="9816">/auth/callback</code>, etc.</p>
</li>
<li data-start="10017" data-end="10336">
<p data-start="10019" data-end="10336"><code data-start="10019" data-end="10050">controllers/authController.js</code> → contains PKCE + token exchange + JWKS validation + session logic.</p>
</li>
<li data-start="10337" data-end="10581">
<p data-start="10339" data-end="10581"><code data-start="10339" data-end="10359">utils/auth/pkce.js</code> → PKCE generator utilities.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bg_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<h3 data-start="10583" data-end="10614"><strong data-start="10587" data-end="10614">Users Table / Data Flow</strong></h3>
<ul data-start="10615" data-end="11221">
<li data-start="10615" data-end="10882">
<p data-start="10617" data-end="10882"><code data-start="10617" data-end="10639">models/usersModel.js</code> → user upsert &amp; ID mapping to <code data-start="10670" data-end="10681">buwana_id</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bh_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="10883" data-end="11221">
<p data-start="10885" data-end="11221"><code data-start="10885" data-end="10913">hopeturtle_schema_v1.1.sql</code> → ensure <code data-start="10923" data-end="10933">users_tb</code> schema with <code data-start="10946" data-end="10957">buwana_id</code> primary key and related foreign keys in app tables.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bi_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<h3 data-start="11223" data-end="11259"><strong data-start="11227" data-end="11259">UI Links / App ID References</strong></h3>
<ul data-start="11260" data-end="12142">
<li data-start="11260" data-end="11582">
<p data-start="11262" data-end="11582"><code data-start="11262" data-end="11281">views/profile.ejs</code> → uses a hardcoded <code data-start="11301" data-end="11324">app=hope_8fc3caabded4</code> in Buwana profile &amp; feedback links (must change for new app).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bj_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="11583" data-end="11882">
<p data-start="11585" data-end="11882"><code data-start="11585" data-end="11609">views/partials/nav.ejs</code> → has sign-up links with same hardcoded <code data-start="11650" data-end="11673">app=hope_8fc3caabded4</code>.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bk_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="11883" data-end="12142">
<p data-start="11885" data-end="12142"><code data-start="11885" data-end="11902">views/login.ejs</code> → ensure login CTA is correct for new app branding.<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bl_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<hr data-start="12144" data-end="12147">
<h2 data-start="12149" data-end="12200">B) Environment Variables to Set for Your New App</h2>
<p data-start="12201" data-end="12316">From <code data-start="12206" data-end="12221">config/env.js</code> and <code data-start="12226" data-end="12240">.env.example</code>, you should define <strong data-start="12260" data-end="12267">all</strong> of the following (with new values for your app):</p>
<h3 data-start="12318" data-end="12340"><strong data-start="12322" data-end="12340">Buwana / OAuth</strong></h3>
<ul data-start="12341" data-end="14493">
<li data-start="12341" data-end="12573">
<p data-start="12343" data-end="12573"><code data-start="12343" data-end="12361">BUWANA_CLIENT_ID</code> (your new app client ID).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bm_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="12574" data-end="12806">
<p data-start="12576" data-end="12806"><code data-start="12576" data-end="12598">BUWANA_AUTHORIZE_URL</code> (authorize endpoint).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bn_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="12807" data-end="13031">
<p data-start="12809" data-end="13031"><code data-start="12809" data-end="12827">BUWANA_TOKEN_URL</code> (token endpoint).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bo_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="13032" data-end="13280">
<p data-start="13034" data-end="13280"><code data-start="13034" data-end="13051">BUWANA_JWKS_URI</code> (JWKS endpoint for ID token verification).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bp_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="13281" data-end="13553">
<p data-start="13283" data-end="13553"><code data-start="13283" data-end="13304">BUWANA_REDIRECT_URI</code> <strong data-start="13305" data-end="13311">or</strong> <code data-start="13312" data-end="13326">REDIRECT_URI</code> (must match the new app’s callback URL).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bq_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="13554" data-end="13810">
<p data-start="13556" data-end="13810"><code data-start="13556" data-end="13570">BUWANA_SCOPE</code> (e.g., <code data-start="13578" data-end="13622">openid profile email buwana:earthlingEmoji</code>).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_br_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="13811" data-end="14042">
<p data-start="13813" data-end="14042"><code data-start="13813" data-end="13829">BUWANA_API_URL</code> (base URL for Buwana API).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bs_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="14043" data-end="14493">
<p data-start="14045" data-end="14493"><code data-start="14045" data-end="14064">BUWANA_PUBLIC_KEY</code> (listed as required even though not currently used in code).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bt_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bu_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<h3 data-start="14495" data-end="14521"><strong data-start="14499" data-end="14521">Session / Security</strong></h3>
<ul data-start="14522" data-end="15666">
<li data-start="14522" data-end="14726">
<p data-start="14524" data-end="14726"><code data-start="14524" data-end="14540">SESSION_SECRET</code><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_bv_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="14727" data-end="14936">
<p data-start="14729" data-end="14936"><code data-start="14729" data-end="14750">SESSION_COOKIE_NAME</code><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_c0_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="14937" data-end="15179">
<p data-start="14939" data-end="15179"><code data-start="14939" data-end="14962">SESSION_COOKIE_DOMAIN</code> (set to your new apex domain).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_c1_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="15180" data-end="15432">
<p data-start="15182" data-end="15432"><code data-start="15182" data-end="15207">SESSION_COOKIE_SAMESITE</code> (should be <code data-start="15219" data-end="15225">none</code> for OAuth redirect).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_c2_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
<li data-start="15433" data-end="15666">
<p data-start="15435" data-end="15666"><code data-start="15435" data-end="15447">JWT_SECRET</code> (used elsewhere for auth logic).<span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_c3_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<h3 data-start="15668" data-end="15684"><strong data-start="15672" data-end="15684">Database</strong></h3>
<ul data-start="15685" data-end="15924">
<li data-start="15685" data-end="15924">
<p data-start="15687" data-end="15924"><code data-start="15687" data-end="15696">DB_HOST</code>, <code data-start="15698" data-end="15707">DB_PORT</code>, <code data-start="15709" data-end="15718">DB_USER</code>, <code data-start="15720" data-end="15729">DB_PASS</code>, <code data-start="15731" data-end="15740">DB_NAME</code><span class="bg-token-bg-secondary text-token-text-secondary mx-0.5 inline-flex aspect-square size-min cursor-default items-center justify-center rounded-full p-1" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_c4_" data-state="closed"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="size-[10px]"><use href="https://chatgpt.com/cdn/assets/sprites-core-eri7ssmm.svg#e6a16c" fill="currentColor"></use></svg></span></p>
</li>
</ul>
<blockquote data-start="15926" data-end="16187">
<p data-start="15928" data-end="16187">The <code data-start="15932" data-end="15946">.env.example</code> file in this repo gives an example set (adjust as needed).</p>
</blockquote>
<hr data-start="16189" data-end="16192">
<h1 data-start="16194" data-end="16254">✅ Recommended Build Spec for Your New App (Mirror Pattern)</h1>
<ol data-start="16255" data-end="16754">
<li data-start="16255" data-end="16310">
<p data-start="16258" data-end="16310"><strong data-start="16258" data-end="16285">Clone project structure</strong> (Express + EJS + MySQL).</p>
</li>
<li data-start="16311" data-end="16472">
<p data-start="16314" data-end="16320">Reuse:</p>
<ul data-start="16324" data-end="16472">
<li data-start="16324" data-end="16369">
<p data-start="16326" data-end="16369">PKCE flow (<code data-start="16337" data-end="16356">authController.js</code> + <code data-start="16359" data-end="16368">pkce.js</code>)</p>
</li>
<li data-start="16373" data-end="16415">
<p data-start="16375" data-end="16415">MySQL session store logic in <code data-start="16404" data-end="16415">server.js</code></p>
</li>
<li data-start="16419" data-end="16472">
<p data-start="16421" data-end="16472">Users table schema (with <code data-start="16446" data-end="16457">buwana_id</code> as primary ID)</p>
</li>
</ul>
</li>
<li data-start="16473" data-end="16622">
<p data-start="16476" data-end="16484">Replace:</p>
<ul data-start="16488" data-end="16622">
<li data-start="16488" data-end="16540">
<p data-start="16490" data-end="16540">Hardcoded <code data-start="16500" data-end="16523">app=hope_8fc3caabded4</code> values in views.</p>
</li>
<li data-start="16544" data-end="16590">
<p data-start="16546" data-end="16590"><code data-start="16546" data-end="16564">BUWANA_CLIENT_ID</code> and <code data-start="16569" data-end="16590">BUWANA_REDIRECT_URI</code></p>
</li>
<li data-start="16594" data-end="16622">
<p data-start="16596" data-end="16622">Cookie domain (new domain)</p>
</li>
</ul>
</li>
<li data-start="16623" data-end="16754">
<p data-start="16626" data-end="16676">Register the new app’s <strong data-start="16649" data-end="16665">callback URL</strong> in Buwana:</p>
<ul data-start="16680" data-end="16754">
<li data-start="16680" data-end="16754">
<p data-start="16682" data-end="16754"><code data-start="16682" data-end="16718">https://&lt;new-domain&gt;/auth/callback</code> (must match <code data-start="16731" data-end="16752">BUWANA_REDIRECT_URI</code>).</p>
</li>
</ul>
</li>
</ol>
<hr data-start="16756" data-end="16759">
<h1 data-start="16761" data-end="16795">Commands used (for traceability)</h1>
<ul data-start="16796" data-end="17331">
<li data-start="16796" data-end="16821">
<p data-start="16798" data-end="16821"><code data-start="16798" data-end="16821">rg -n "buwana|Buwana"</code></p>
</li>
<li data-start="16822" data-end="16855">
<p data-start="16824" data-end="16855"><code data-start="16824" data-end="16855">sed -n '1,220p' config/env.js</code></p>
</li>
<li data-start="16856" data-end="16885">
<p data-start="16858" data-end="16885"><code data-start="16858" data-end="16885">sed -n '1,220p' server.js</code></p>
</li>
<li data-start="16886" data-end="16924">
<p data-start="16888" data-end="16924"><code data-start="16888" data-end="16924">sed -n '1,240p' routes/api/auth.js</code></p>
</li>
<li data-start="16925" data-end="16974">
<p data-start="16927" data-end="16974"><code data-start="16927" data-end="16974">sed -n '1,560p' controllers/authController.js</code></p>
</li>
<li data-start="16975" data-end="17013">
<p data-start="16977" data-end="17013"><code data-start="16977" data-end="17013">sed -n '1,200p' utils/auth/pkce.js</code></p>
</li>
<li data-start="17014" data-end="17054">
<p data-start="17016" data-end="17054"><code data-start="17016" data-end="17054">sed -n '1,240p' models/usersModel.js</code></p>
</li>
<li data-start="17055" data-end="17085">
<p data-start="17057" data-end="17085"><code data-start="17057" data-end="17085">sed -n '1,200p' README2.md</code></p>
</li>
<li data-start="17086" data-end="17118">
<p data-start="17088" data-end="17118"><code data-start="17088" data-end="17118">sed -n '1,140p' .env.example</code></p>
</li>
<li data-start="17119" data-end="17175">
<p data-start="17121" data-end="17175"><code data-start="17121" data-end="17175">rg -n "users_tb|sessions" hopeturtle_schema_v1.1.sql</code></p>
</li>
<li data-start="17176" data-end="17222">
<p data-start="17178" data-end="17222"><code data-start="17178" data-end="17222">sed -n '1,120p' hopeturtle_schema_v1.1.sql</code></p>
</li>
<li data-start="17223" data-end="17256">
<p data-start="17225" data-end="17256"><code data-start="17225" data-end="17256">sed -n '1,220p' routes/web.js</code></p>
</li>
<li data-start="17257" data-end="17295">
<p data-start="17259" data-end="17295"><code data-start="17259" data-end="17295">sed -n '1,220p' middleware/auth.js</code></p>
</li>
<li data-start="17296" data-end="17331">
<p data-start="17298" data-end="17331"><code data-start="17298" data-end="17331">sed -n '1,200p' views/login.ejs</code></p>
</li>
</ul>
<hr data-start="17333" data-end="17336">
<p data-start="17338" data-end="17484" data-is-last-node="" data-is-only-node="">If you want, I can also produce a <strong data-start="17372" data-end="17397">ready-to-run scaffold</strong> for your new Node app that already contains the Buwana auth wiring and minimal routes.</p></div>