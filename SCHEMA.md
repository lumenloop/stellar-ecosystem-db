# Stellar Ecosystem Directory Export Schema

This file is generated from the export wire Zod schemas in `@lumenloop/contracts`. Do not edit it by hand.

## Whole-tree manifest

The complete desired tree contains this `SCHEMA.md`, `README.md`, `CONTRIBUTING.md`, zero or more `projects/<slug>.yaml` files, zero or more `contracts/<slug>.yaml` files, one `funding/<program>.yaml` file for each program beyond SCF that has a standing record, and `report.md`. Networks are not exported: no network entry, part, token, contract or report row is published. A relation or `parent` whose surviving endpoint is a network or its part is omitted. An existing target `networks/` root is removed by the publisher; it is never accepted in a desired manifest. Other paths absent from the desired managed tree are removed by omission, without per-path action entries. Unmanaged roots are preserved.

## Public stored values

Hidden and test entries are excluded even when they hold SCF awards, along with their parts, tokens and contracts. Hidden relation targets are omitted. Public fields carry the stored values shown by the directory, with links and report addresses in the form their descriptions below give: an open disagreement does not blank a description, link, category, tag, country, alias, type or operating region. Hidden links and links owned by a part are excluded from the entity's fields. Unapplied claims never supply exported values; the conflict queue remains unchanged.

## Entity types

Every exported entry has a top-level `type` immediately after `title`: its active terminal `entity_type` taxonomy slug, including a subtype such as `foundation`, rather than a display name or category. The vocabulary is described in the project schema below. An entry with no assigned type exports `project`, matching the directory kind rule without writing that default back to the database. An unavailable assigned type remains `null`; it is never relabelled as a project. Tokens and contracts remain nested or owner-keyed records, not independently typed directory entries.

## Status and page

`status` is the project's operating status as its team or Lumen Loop staff stated it: one of `operating`, `paused`, `shut_down`, `acquired`, `became_another`, `unknown`; a project whose status no one has stated is `unknown`. Both follow `type`. `page` is its page on Lumen Loop, without the scheme.

## Funding

`scf` carries a project's Stellar Community Fund awards, as before. Funding from every other program is a funding record: a project's `funding` list holds the records linked to it, and `funding/<program>.yaml` holds every standing record of that program, linked or not, each with the `projects` it is linked to. No SCF award appears in `funding`, so the two never count the same money twice. A record names its `recipient` as its sources do, and a recipient the directory does not list has `projects: []`. An undisclosed amount is `amount_usd: null` with `undisclosed: true`, never 0. A record's `summary` is the one or two sentences Lumen Loop's lists show, or null; its full text is read from Lumen Loop and not carried here. The records are the ones Lumen Loop's funding search shows anyone, with the same fields except the body; their `sources` are the public addresses of their citations, so a citation with no public page is left out.

| Program | Name | Tracks |
|---------|------|--------|
| `enterprise_fund` | Stellar Enterprise Fund | `core` (Core), `matching_fund` (Matching Fund) |
| `sdf_grant` | SDF grant | `rnd` (Research and development) |
| `sdf_treasury` | SDF operational treasury | none |
| `sdf_assets_liquidity` | SDF Assets and Liquidity | none |

Instruments: `grant` (Grant), `equity` (Equity), `convertible` (Convertible), `debt` (Debt), `fund_lp` (Fund LP stake), `asset_allocation` (Asset allocation). Standings: `active` (Active), `exited` (Exited), `wound_down` (Wound down).

## Project images

The image wire keys are `icon`, `logo`, `og_image`, `avatar`. Every value is an absolute HTTPS URL on the pinned CDN host `media.lumenloop.com` for an approved CDN-backed winner. A public CDN key is relative ASCII whose slash-delimited segments start with an alphanumeric, underscore, or hyphen and otherwise contain only alphanumerics, dot, underscore, or hyphen. A malformed candidate is excluded from the winner competition, so the next valid candidate wins. Individual keys may be absent when no publishable candidate exists; when every key is unavailable, `images` is null.

- `icon`: winner of storage slot `icon`.
- `logo`: winner of storage slot `logo`.
- `og_image`: derived winner of storage slot `og`.
- `avatar`: derived winner of storage slot `icon` restricted to exact source `github_avatar`.

`apple_touch` is retired as a wire key; its storage-era value folds into `icon`.

The public, timestamp-free `report.md` records only the bare `dropped_wire_keys: N` count. Per-key `slug`/`wireKey`/`imageId` identity remains private in the `projects.export` capability result and structured warning.

## `projects/<slug>.yaml`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "title": {
      "type": "string"
    },
    "type": {
      "description": "The active terminal entity_type taxonomy slug. An entry with no assigned type exports project; an unavailable assigned type is null. The directory roots are project, organisation, network, with sub-types below exactly one root. Networks and their sub-types are not exported.",
      "type": [
        "string",
        "null"
      ]
    },
    "status": {
      "type": "string",
      "enum": [
        "operating",
        "paused",
        "shut_down",
        "acquired",
        "became_another",
        "unknown"
      ],
      "description": "Its operating status as its team or Lumen Loop staff stated it; unknown until someone states one."
    },
    "page": {
      "type": "string",
      "description": "Its page on Lumen Loop, without the scheme."
    },
    "other_names": {
      "anyOf": [
        {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "parent": {
      "description": "The title of the exported entity this one is structurally part of, or null: the target of its part_of relation, whose slug `relations` lists. A network target is omitted. With two, the one with the lowest slug.",
      "type": [
        "string",
        "null"
      ]
    },
    "description": {
      "type": "string"
    },
    "links": {
      "type": "object",
      "properties": {
        "website": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "x": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "github": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "discord": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "telegram": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "reddit": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "medium": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "youtube": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "linkedin": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "farcaster": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "docs": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "blog": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "other": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "instagram": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tiktok": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "linktree": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": [
        "website",
        "x",
        "github",
        "discord",
        "telegram",
        "reddit",
        "medium",
        "youtube",
        "linkedin",
        "farcaster",
        "docs",
        "blog",
        "other",
        "instagram",
        "tiktok",
        "linktree"
      ],
      "additionalProperties": false,
      "description": "Each value without its scheme or a leading www. An x, instagram, tiktok or linktree value is the bare handle and a reddit value r/<community> or u/<user> when the link is just that profile or community. instagram, tiktok and linktree hold the links on those hosts; other holds the rest."
    },
    "attributes": {
      "type": "object",
      "properties": {
        "category": {
          "description": "The category name.",
          "type": [
            "string",
            "null"
          ]
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Topic names, sorted."
        },
        "operating_region": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Names of the regions it serves, sorted."
        },
        "based_in": {
          "description": "The name of the country it is based in.",
          "type": [
            "string",
            "null"
          ]
        }
      },
      "required": [
        "category",
        "tags",
        "operating_region",
        "based_in"
      ],
      "additionalProperties": false
    },
    "images": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "icon": {
              "type": "string",
              "pattern": "^https:\\/\\/media\\.lumenloop\\.com\\/[A-Za-z0-9_-][A-Za-z0-9._-]*(\\/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$",
              "description": "Absolute HTTPS URL on the approved directory-image CDN host media.lumenloop.com."
            },
            "logo": {
              "type": "string",
              "pattern": "^https:\\/\\/media\\.lumenloop\\.com\\/[A-Za-z0-9_-][A-Za-z0-9._-]*(\\/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$",
              "description": "Absolute HTTPS URL on the approved directory-image CDN host media.lumenloop.com."
            },
            "og_image": {
              "type": "string",
              "pattern": "^https:\\/\\/media\\.lumenloop\\.com\\/[A-Za-z0-9_-][A-Za-z0-9._-]*(\\/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$",
              "description": "Absolute HTTPS URL on the approved directory-image CDN host media.lumenloop.com."
            },
            "avatar": {
              "type": "string",
              "pattern": "^https:\\/\\/media\\.lumenloop\\.com\\/[A-Za-z0-9_-][A-Za-z0-9._-]*(\\/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$",
              "description": "Absolute HTTPS URL on the approved directory-image CDN host media.lumenloop.com."
            }
          },
          "additionalProperties": false
        },
        {
          "type": "null"
        }
      ],
      "description": "Approved CDN-backed image winners. An unavailable key is omitted, never null."
    },
    "mainnet": {
      "type": "object",
      "properties": {
        "tokens": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "code": {
                "type": "string"
              },
              "issuer": {
                "type": "string"
              },
              "decimals": {
                "type": "integer",
                "minimum": 0,
                "maximum": 9007199254740991
              }
            },
            "required": [
              "code",
              "issuer",
              "decimals"
            ],
            "additionalProperties": false
          }
        },
        "audits": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {
                "type": "string"
              },
              "url": {
                "description": "The report address without its scheme or a leading www.",
                "type": [
                  "string",
                  "null"
                ]
              },
              "date": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "auditor": {
                "type": [
                  "string",
                  "null"
                ]
              }
            },
            "required": [
              "name",
              "url",
              "date",
              "auditor"
            ],
            "additionalProperties": false
          }
        }
      },
      "required": [
        "tokens",
        "audits"
      ],
      "additionalProperties": false
    },
    "is_scf": {
      "type": "boolean"
    },
    "scf": {
      "anyOf": [
        {
          "type": "object",
          "properties": {
            "awarded_round": {
              "type": "array",
              "items": {
                "anyOf": [
                  {
                    "type": "integer",
                    "minimum": -9007199254740991,
                    "maximum": 9007199254740991
                  },
                  {
                    "type": "string"
                  }
                ]
              },
              "description": "One entry per qualifying SCF award with a round: numeric rounds ascending, then the labels of awards with no numeric round, bytewise sorted. A round with two awards appears twice. Entry i pairs with submission_urls entry i."
            },
            "awarded_total": {
              "anyOf": [
                {
                  "type": "integer",
                  "exclusiveMinimum": 0,
                  "maximum": 9007199254740991
                },
                {
                  "type": "null"
                }
              ],
              "description": "The approved SCF award in whole USD: each qualifying award its budget, or the amount paid when it has none; null when zero."
            },
            "submission_urls": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "The public submission page of each awarded_round entry, at the same index, without a scheme like every link here; non-awarded and name-only links are excluded."
            },
            "total_paid_usd": {
              "type": "number",
              "description": "The amount SCF has paid out so far, in USD."
            }
          },
          "required": [
            "awarded_round",
            "awarded_total",
            "submission_urls",
            "total_paid_usd"
          ],
          "additionalProperties": false
        },
        {
          "type": "null"
        }
      ]
    },
    "funding": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "The record id, the same in every file and on Lumen Loop."
          },
          "program": {
            "type": "string",
            "enum": [
              "enterprise_fund",
              "sdf_grant",
              "sdf_treasury",
              "sdf_assets_liquidity"
            ]
          },
          "recipient": {
            "type": "string",
            "description": "Who received it, as its sources name them."
          },
          "title": {
            "type": "string"
          },
          "summary": {
            "description": "One or two sentences on what it was; null until one is written.",
            "type": [
              "string",
              "null"
            ]
          },
          "track": {
            "description": "The track within the program, or null.",
            "type": [
              "string",
              "null"
            ]
          },
          "instrument": {
            "anyOf": [
              {
                "type": "string",
                "enum": [
                  "grant",
                  "equity",
                  "convertible",
                  "debt",
                  "fund_lp",
                  "asset_allocation"
                ]
              },
              {
                "type": "null"
              }
            ],
            "description": "What the money bought; null when not disclosed."
          },
          "amount_usd": {
            "anyOf": [
              {
                "type": "number",
                "exclusiveMinimum": 0
              },
              {
                "type": "null"
              }
            ],
            "description": "The amount in US dollars at announcement; null when undisclosed, never 0."
          },
          "undisclosed": {
            "type": "boolean",
            "description": "True when the amount was not disclosed."
          },
          "announced_on": {
            "anyOf": [
              {
                "type": "string",
                "description": "When it was announced, to the precision its sources give: a year, a month or a day."
              },
              {
                "type": "null"
              }
            ],
            "description": "When it was announced, as precisely as its sources say: YYYY, YYYY-MM or YYYY-MM-DD."
          },
          "standing": {
            "type": "string",
            "enum": [
              "active",
              "exited",
              "wound_down"
            ]
          },
          "acquirer": {
            "description": "Who acquired the recipient; named only on an exited record.",
            "type": [
              "string",
              "null"
            ]
          },
          "note": {
            "type": [
              "string",
              "null"
            ]
          },
          "sources": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Its public sources without their scheme: a link as cited, a Lumen Loop document as its page, with ?t=<seconds> for a moment in a recording. A source that is not public is left out."
          }
        },
        "required": [
          "id",
          "program",
          "recipient",
          "title",
          "summary",
          "track",
          "instrument",
          "amount_usd",
          "undisclosed",
          "announced_on",
          "standing",
          "acquirer",
          "note",
          "sources"
        ],
        "additionalProperties": false
      },
      "description": "Its funding records beyond SCF, newest announcement first, then by id; SCF awards are in scf alone. funding/<program>.yaml holds every record of each program, the ones linked to no exported project included."
    },
    "parts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "slug": {
            "type": "string",
            "maxLength": 80,
            "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
            "description": "The part slug, unique within its entity."
          },
          "name": {
            "type": "string"
          },
          "kind": {
            "type": "string",
            "enum": [
              "product",
              "service",
              "program",
              "team",
              "initiative",
              "event_series"
            ]
          },
          "status": {
            "type": "string",
            "enum": [
              "active",
              "sunset",
              "retired"
            ]
          },
          "one_liner": {
            "type": [
              "string",
              "null"
            ]
          },
          "parent_part": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 80,
                "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
              },
              {
                "type": "null"
              }
            ],
            "description": "The slug of the part this one sits under in the same entity, or null."
          }
        },
        "required": [
          "slug",
          "name",
          "kind",
          "status",
          "one_liner",
          "parent_part"
        ],
        "additionalProperties": false
      },
      "description": "The entity's live parts, in slug order; a merged or promoted part is not listed."
    },
    "relations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "relation": {
            "type": "string",
            "enum": [
              "part_of",
              "operated_by",
              "built_on",
              "uses",
              "integrates_with",
              "fork_of",
              "partner_of",
              "affiliated_with"
            ]
          },
          "source_part": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 80,
                "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
              },
              {
                "type": "null"
              }
            ],
            "description": "The part of this entity the relation starts at, or null for the entity itself."
          },
          "target": {
            "type": "string",
            "description": "The slug of the related entity."
          },
          "target_part": {
            "anyOf": [
              {
                "type": "string",
                "maxLength": 80,
                "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
              },
              {
                "type": "null"
              }
            ],
            "description": "The part of the related entity the relation ends at, or null for the entity itself."
          }
        },
        "required": [
          "relation",
          "source_part",
          "target",
          "target_part"
        ],
        "additionalProperties": false
      },
      "description": "The relations this entity holds, each listed once, on this file, and read as: this entity (or its `source_part`) <relation> `target` (or its `target_part`). A merged or promoted endpoint is followed to its surviving entity or part; a relation whose surviving target is hidden, a test entry or a network (including its parts) is not exported."
    }
  },
  "required": [
    "title",
    "type",
    "status",
    "page",
    "other_names",
    "parent",
    "description",
    "links",
    "attributes",
    "images",
    "mainnet",
    "is_scf",
    "scf",
    "funding",
    "parts",
    "relations"
  ],
  "additionalProperties": false
}
```

## `contracts/<slug>.yaml`

Each contract file is an array with this schema:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {
        "type": "string"
      },
      "label": {
        "type": [
          "string",
          "null"
        ]
      },
      "is_pool": {
        "type": "boolean"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    },
    "required": [
      "id",
      "label",
      "is_pool",
      "tags"
    ],
    "additionalProperties": false
  }
}
```

## `funding/<program>.yaml`

Each funding file is an array with this schema:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {
        "type": "string",
        "description": "The record id, the same in every file and on Lumen Loop."
      },
      "program": {
        "type": "string",
        "enum": [
          "enterprise_fund",
          "sdf_grant",
          "sdf_treasury",
          "sdf_assets_liquidity"
        ]
      },
      "recipient": {
        "type": "string",
        "description": "Who received it, as its sources name them."
      },
      "title": {
        "type": "string"
      },
      "summary": {
        "description": "One or two sentences on what it was; null until one is written.",
        "type": [
          "string",
          "null"
        ]
      },
      "track": {
        "description": "The track within the program, or null.",
        "type": [
          "string",
          "null"
        ]
      },
      "instrument": {
        "anyOf": [
          {
            "type": "string",
            "enum": [
              "grant",
              "equity",
              "convertible",
              "debt",
              "fund_lp",
              "asset_allocation"
            ]
          },
          {
            "type": "null"
          }
        ],
        "description": "What the money bought; null when not disclosed."
      },
      "amount_usd": {
        "anyOf": [
          {
            "type": "number",
            "exclusiveMinimum": 0
          },
          {
            "type": "null"
          }
        ],
        "description": "The amount in US dollars at announcement; null when undisclosed, never 0."
      },
      "undisclosed": {
        "type": "boolean",
        "description": "True when the amount was not disclosed."
      },
      "announced_on": {
        "anyOf": [
          {
            "type": "string",
            "description": "When it was announced, to the precision its sources give: a year, a month or a day."
          },
          {
            "type": "null"
          }
        ],
        "description": "When it was announced, as precisely as its sources say: YYYY, YYYY-MM or YYYY-MM-DD."
      },
      "standing": {
        "type": "string",
        "enum": [
          "active",
          "exited",
          "wound_down"
        ]
      },
      "acquirer": {
        "description": "Who acquired the recipient; named only on an exited record.",
        "type": [
          "string",
          "null"
        ]
      },
      "note": {
        "type": [
          "string",
          "null"
        ]
      },
      "sources": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "Its public sources without their scheme: a link as cited, a Lumen Loop document as its page, with ?t=<seconds> for a moment in a recording. A source that is not public is left out."
      },
      "projects": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "The slugs of the exported projects it is linked to, sorted; empty for a recipient the directory does not list."
      }
    },
    "required": [
      "id",
      "program",
      "recipient",
      "title",
      "summary",
      "track",
      "instrument",
      "amount_usd",
      "undisclosed",
      "announced_on",
      "standing",
      "acquirer",
      "note",
      "sources",
      "projects"
    ],
    "additionalProperties": false
  },
  "description": "Every standing record of one program, newest announcement first, then by id."
}
```
