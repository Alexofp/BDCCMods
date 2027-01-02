
<!-- [agent: model=unknown-model (gemini) | 2026-11-25] Initially created the structure of Agent Attribution Comments -->
<!-- [Human edited | 2026-11-25] Changed header to also include other filetypes that supports comments -->
<!-- [agent: model=unknown-model (gemini) | 2026-11-26] Propagated comment-able file support across all sections and headers -->
<!-- [agent: model=unknown-model (gemini) | 2026-12-01] Added disclosureLog.txt logging rule with ISO timestamps and action descriptions -->
## Godot 3.6.2 Agent Attribution Comments (.gd, .tscn, and Comment-Supporting Files)

These rules mainly apply to GDScript (`.gd`) and scene (`.tscn`) files in this Godot 3.6.2 project. You may also apply these rules to other files that support comments.

Whenever you write, modify, or refactor code, scene definitions, or other comment-supporting content in a `.gd`, `.tscn`, or other applicable file, add a concise self-identification comment stating the model used and summarizing what changed.

### Scope and Triggers
- **Modified or added blocks:** Place a comment immediately above or adjacent to modified/added functions, signals, exported/member variables, nodes, properties, connections, or other changed blocks in comment-supporting files.
- **Multi-agent handoffs:** If another agent already commented on a block and you modify it, append a new attribution comment line rather than deleting earlier attribution lines unless the block is replaced entirely.
- **Untouched code:** Do not add comments to lines, nodes, blocks, or files you only read or did not change.

### What to Include
1. **Model:** The exact model identifier/name you are running under (or sub-agent/role models when multiple models collaborate). If your exact model ID is unavailable in your runtime context, write `unknown-model` and note your agent/tool identity.
2. **Summary:** A short, factual note on what changed in the `.gd`, `.tscn`, or other comment-supporting file.
3. **Date (optional):** `YYYY-MM-DD` when helpful for tracking changes.

### Comment Examples

#### GDScript (`.gd`) using `#`
```gdscript
# [agent: model=claude-sonnet-4-5 | 2026-11-25] Clamped velocity to max_speed after input handling.
func _physics_process(delta: float) -> void:
	_update_movement(delta)

```

#### Scene file (`.tscn`) using `;`

```tscn
; [agent: model=gpt-5 | 2026-11-25] Added CollisionShape2D under Player body node.
[node name="CollisionShape2D" type="CollisionShape2D" parent="Player"]
shape = SubResource( 1 )

```

#### Other comment-supporting files (e.g., shaders or scripts using `//` or `#`)

```glsl
// [agent: model=gemini-2.5-pro | 2026-11-26] Adjusted fragment tint mix factor.
COLOR.rgb = mix(COLOR.rgb, tint_color.rgb, 0.5);

```

#### Multi-agent collaboration on the same block

```gdscript
# [agent: model=gpt-5 | 2026-11-25] Added initial health clamp and signal emission.
# [agent: model=gemini-2.5-pro | 2026-11-25] Prevented negative damage when armor exceeds incoming hit.
func apply_damage(amount: int) -> void:
	var final_damage := max(0, amount - armor)
	hp = max(0, hp - final_damage)
	emit_signal("health_changed", hp)

```

### Guardrails

- **Match comment syntax to file type:** Use `#` single-line comments in `.gd` files, `;` single-line comments in `.tscn` files, and the native comment syntax of any other comment-supporting file you edit (do not add comments to formats that do not support them). Do not use Godot 4 style `##` doc comments.
- **Keep Godot 3.6.2 and other files valid:** Do not alter resource IDs, node paths, syntax, or formatting in ways that break parsing. Note that re-saving a `.tscn` file in the Godot editor can rewrite or strip manual comments, so keep notes concise and factual.

---

## Agent Activity Disclosure Log (`disclosureLog.txt`)

In addition to inline attribution comments, agents must maintain an append-only activity log at `disclosureLog.txt` in the root of the tool's working directory.

### Trigger and Behavior

* **When to log:** Whenever an agent performs a task or modifies files in the workspace (including files that do not support inline comments), append a new entry to `disclosureLog.txt` in the working directory root. Create the file if it does not yet exist.
* **Preserve history:** Always append to the end of `disclosureLog.txt`; never overwrite, truncate, or delete existing log entries.

### Entry Format

Each line must include an ISO 8601 timestamp, the agent/model identifier, and a brief factual description of what the agent did:

```text
2026-12-01T10:11:00+07:00 | model=claude-sonnet-4-5 | Refactored player movement physics and updated CollisionShape2D in Player.tscn.
2026-12-01T10:25:14+07:00 | model=unknown-model (gemini) | Added disclosureLog.txt logging rule to AGENTS.md.

```
