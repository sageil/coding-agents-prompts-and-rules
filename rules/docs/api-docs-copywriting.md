# Copywriting Guidelines (Optimized for Clarity, Actionability, and User Focus)

## Keep It Clear and Concise
- Eliminate all fluff. Every word must serve a purpose.
- **Example:** Instead of *"Your cluster will start as soon as possible,"* say **"Launch instantly."**

## No Fluff or Marketing Speak
- Replace vague or promotional language with concrete, actionable statements.
- **Example:** Instead of *"Unlock the power of GPUs,"* say **"Deploy an H100 GPU cluster."**

## Action-Oriented Language
- Focus exclusively on what the user must do.
- **Example:** Instead of *"You will need the SF Compute CLI and kubectl,"* say **"Install @SF Compute CLI and @kubectl to access your cluster."**

## Consistent Formatting & Terminology
- Use uniform terms throughout (e.g., **"Cluster Duration"** not "Run Time").
- Always use numerals: **"8 GPUs"**, not **"eight GPUs"**.

## Be Precise About Technical Details
- Explicitly state installation requirements or feature availability.
- If a feature is unavailable, clarify status and offer alternatives.
- **Example:** Persistent storage (Coming soon). Contact support for temporary solutions.

## No Redundant Information
- Never repeat known facts.
- **Example:** Instead of *"You are placing an order for a K8s cluster,"* simply say **"Proceed to deploy your cluster."**

## Make Buttons and Actions Clear
- Replace vague labels with specific, user-focused actions:
  - **"Place Order"** → **"Confirm Order"** (if payment isn’t immediate)
  - **"Make Changes"** → **"Edit Order"**
- All buttons must be in title case and clearly describe the action.

## Neutral, Professional Tone
- Avoid casual or emotional language unless intentional.
- **Example:** Instead of *"Almost there! Just install this tool,"* say **"Install @SF Compute CLI and @kubectl to access your cluster."**

## Anticipate User Questions
- Proactively address potential confusion.
- **Example:** If persistent storage isn’t available, state: **"Persistent storage (Coming soon). Contact us for alternatives."**

## Integrated UI Copy
- Embed help text directly in context; avoid isolated tooltips or distant explanations.
- **Example:** Instead of a separate help section, show: *"Use InfiniBand networking (high-speed data transfer between nodes)."*

## Avoid Ambiguous Timeframes
- Be exact about timing.
- **Example:** Instead of *"Your cluster will start shortly,"* say **"Your cluster will be ready in under 60 seconds."**

## User-Centered Language
- Focus on the user’s needs, not system behavior.
- **Example:** Instead of *"The system allocates GPUs,"* say **"Your cluster has dedicated GPUs."**

## Don’t Assume Prior Knowledge
- Briefly explain technical terms when needed.
- **Example:** Instead of *"Use InfiniBand networking,"* say **"Use InfiniBand networking (high-speed data transfer between nodes)."**

## Default to Positive, Problem-Solving Language
- Frame messages as encouraging and solution-focused.
- **Example:** Instead of *"Your order failed,"* say **"Something went wrong—try again or contact support."**

## Minimize Distractions in Critical Actions
- During key workflows (e.g., checkout), keep focus tight.
- **Example:**
  - Bad: *"You're about to place an order for a cluster. Did you know we also offer persistent storage? Contact us for more info."*
  - Good: *"Review your order details, then confirm your cluster setup."*

## Write Error Messages That Guide Users
- Don’t just state failure—explain how to fix it.
- **Example:** Instead of *"Invalid API key,"* say **"Your API key is incorrect or expired. Generate a new key in your account settings."**

## Keep Confirmation Messages Clear & Reassuring
- After an action, explain what happens next.
- **Example:** Instead of *"Your order was placed,"* say **"Your cluster is being deployed. You’ll receive access details shortly."**

## Simplify Form Labels and Placeholders
- Labels should be short and direct.
- Placeholders must not repeat labels.
- **Bad:** *"Please enter your email address below:"*
- **Good:** Label: "Email", Placeholder: `<you@example.com>`

## Ensure All CTAs Are Specific
- Every button must clearly describe its action.
- **Bad:** "Submit"
- **Good:** "Deploy Cluster", "Generate API Key"

## Keep It Short, But Not Cryptic
- Use the fewest words possible without losing clarity.
- **Example:** Instead of *"Your cluster is now being provisioned and will be available shortly,"* say **"Provisioning your cluster…"**

## Prioritize Clarity Over Cleverness
- Avoid jargon unless the audience already understands it.
- **Example:** Instead of *"GPU nodes are booting up,"* say **"Your GPUs are starting up."**
- Never use technical terms to sound impressive—only when necessary.

## Show, Don’t Tell
- If an action is obvious from UI elements (e.g., a "Deploy" button), don't restate it.
- **Example:** No need to add *"Click deploy to start your app."* — the label and button suffice.

## Use Sentence Case Everywhere (Except Buttons & Links)
- All text in body copy should be sentence case.
- **Bad:** *"Confirm Your Order"*
- **Good:** *"Confirm your order"*

## Error Messages Should Be Helpful, Not Alarming
- Keep tone calm and constructive.
- **Example:** Instead of *"Error 503: Something went wrong,"* say **"Server is temporarily unavailable. Try again in a few minutes."**

## CTA Buttons Must Be Actionable
- Always describe the action clearly.
- **Good:** "Deploy Cluster", "Generate API Key"
- Avoid vague labels like *OK*, *Done*, or *Close* unless they’re contextually appropriate.

## Use Progressive Disclosure for Complex Info
- Don’t show all settings upfront.
- Add a toggle: *"Show advanced settings"* to reveal configuration options when needed.

## Default to a Professional, Neutral Tone
- Avoid robotic or overly casual language.
- **Example:** Instead of *"Oops! Something went wrong 😢,"* say **"We couldn't complete your request. Try again in a moment."**
- Personality should be subtle—relied on design and trust, not humor.

## Confirm Actions with Context
- After critical actions, provide context to validate success.
- **Example:** After deployment:
  > **"Your app has been deployed. View it live at @yourdomain.com."**

## Avoid Passive Voice
- Use active, direct language.
- **Bad:** *"Your order has been placed."* → **Good:** *You placed your order.*
- **Bad:** *"Clusters are being deployed."* → **Good:** *Deploying your cluster…*

## Maintain Consistent Terminology
- If a feature is called "Cluster Size" in one place, use that term everywhere.
- Inconsistencies reduce trust and usability.

## Assume Users Know What They're Doing
- Don’t over-explain concepts developers already understand.
- **Example:** Instead of *"A Kubernetes cluster is a set of machines that…"*, link to documentation.
- Keep in-product copy focused on action, not education.

## Remove What’s Not Necessary
- Every extra word adds friction.
- **Example:** Instead of *"Your cluster setup is now complete and you can start using it,"* say **"Your cluster is ready."**
