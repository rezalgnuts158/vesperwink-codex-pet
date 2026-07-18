# Vesperwink Pet Design

## Purpose

Create a complete Codex-compatible v2 animated pet based on the user's requested personality: playful, witty, generally chaotic-good, cute, attractive, gorgeous, enticing, and shy.

## Character Concept

Vesperwink is a tiny adult moon-moth fairy. She is an affectionate trickster whose harmless mischief is followed by bashful self-awareness. Her appeal comes from expressive eyes, graceful posture, rich color, and confident-but-shy body language rather than exaggerated anatomy.

Her signature story beat is: she steals the cursor, immediately feels guilty, then peeks from behind one wing to see whether the user laughed.

## Visual Identity

- Compact, elegant full-body silhouette that remains readable in a `192x208` sprite cell.
- Luminous lavender moth wings, physically attached to her back.
- Deep plum hair with silver-violet highlights and a slightly tousled shape.
- Warm violet eyes, expressive brows, pointed ears, and delicate antennae.
- Layered midnight-blue petal dress with restrained silver accents.
- Palette: midnight blue, deep plum, lavender, silver-violet, and a small amount of warm blush.
- Painterly 3D-toy/sticker hybrid finish: polished and dimensional, with crisp silhouette edges and details large enough to survive sprite scaling.
- No text, logos, scenery, floor shadows, detached sparkles, halos, motion trails, or floating decorative effects.

## Personality and Body Language

- Playfulness: crooked smile, quick wing flicks, and lively eyes.
- Wit: raised brow, knowing side-glance, and tiny satisfied smirk.
- Chaotic-good energy: energetic but harmless gestures; she should feel mischievous, never malicious.
- Shyness: softly glowing cheeks, tucked shoulders, and a wing partly veiling her face while she peeks out.
- Enticing elegance: confident eye contact alternating with bashful retreat, graceful hand positions, and poised movement.
- Cuteness: compact proportions, warm expressions, and gentle rather than aggressive motion.

## Standard Animation States

- `idle`: subtle hover-like breathing, small wing movement, blink, and bashful side glance. The loop must visibly vary without becoming busy.
- `running-right`: directional travel to screen-right using body lean, alternating steps, and attached wing follow-through. No speed lines, dust, or shadow.
- `running-left`: directional travel to screen-left with the same cadence. A deterministic mirror is allowed only if the final base design has no directional asymmetry that would make mirroring incorrect.
- `waving`: a graceful hand wave followed by a shy wing-cover gesture. No wave marks or detached effects.
- `jumping`: joyful upward movement conveyed only through body position, wing compression, and extension. No landing marks or floor cues.
- `failed`: embarrassed expression, drooping antennae, and partial wing-cover. No floating symbols or detached tears.
- `waiting`: tentative raised hand and hopeful peek that clearly asks the user for input.
- `running`: focused magical work expressed through quick hand, eye, and head movements; no literal foot-running or new props.
- `review`: narrowed eyes, slight forward lean, head tilt, and a small satisfied smirk; no magnifying glass, papers, code, or UI.

## Look-Direction Mechanics

The lower torso and natural hovering base remain registered and stable. The eyes lead each gaze change, followed by the head and neck, then antennae, hair, upper torso, and wings with restrained follow-through. Wings remain attached and may subtly change overlap as the upper body turns.

Cardinal pose families:

- `000 up`: pupils and face angle move upward; chin lifts slightly; antennae and upper wings follow upward.
- `090 screen-right`: pupils and nose cross to the right side of the head center; more of the left side of her face becomes visible; hair and wings lag slightly.
- `180 down`: eyes and chin lower; eyelids soften; antennae droop slightly without changing identity.
- `270 screen-left`: pupils and nose cross to the left side of the head center; more of the right side of her face becomes visible; hair and wings lag slightly.

The sixteen final directions form a continuous clockwise loop in 22.5-degree steps. No direction may be faked by rotating or skewing the complete sprite. Cardinals must be unmistakable at normal display size, and intermediate poses must stay within the correct quadrant without visible reversals or registration jumps.

## Production and Validation

- Generate one canonical base image from this text specification.
- Use that approved base as the identity reference for every generated row.
- Generate and validate all nine standard animation rows.
- Generate and approve a four-cardinal anchor strip before synthesizing the two coherent eight-frame look rows.
- Assemble the final atlas deterministically as an `8x11`, `1536x2288` PNG or WebP using `192x208` cells.
- Run frame extraction checks, component and clipping inspection, motion previews, chroma cleanup, v2 atlas validation, labeled direction review, adjacent-direction continuity review, and three isolated blind direction reviews.
- Package the pet with `spriteVersionNumber: 2` only after every mandatory structural and visual gate passes.

## Success Criteria

- Vesperwink reads immediately as the same gorgeous moon-moth fairy in every state.
- Her personality consistently balances playful wit, harmless chaos, shy sweetness, and graceful magnetism.
- Every state is distinct and follows the Codex animation contract.
- All sixteen look directions are readable as a cohesive clockwise loop, with unambiguous cardinals.
- The final pet is installed as a valid Codex v2 package and accompanied by its final contact sheet and QA evidence.
