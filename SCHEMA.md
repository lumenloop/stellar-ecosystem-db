# Stellar Ecosystem Directory Export Schema

This file is generated from the export wire Zod schemas in `@lumenloop/contracts`. Do not edit it by hand.

## Files

The repository holds this `SCHEMA.md`, `README.md`, `CONTRIBUTING.md`, `report.md`, one `projects/<slug>.yaml` file per listed project and one `contracts/<slug>.yaml` file per listed project with Soroban contracts. Every export rewrites the whole tree, and a path it no longer writes is removed.

Each file names its project by slug, the file name without `.yaml`. Files refer to a project, and to a part of one, only by slug.

A key with no value is left out: there are no empty lists, empty strings or nulls, except `amount_usd`, which is null when the amount is undisclosed.

## What is listed

Every project listed on Lumen Loop, except networks. Hidden and test entries are left out, with their parts, tokens and contracts. A relation to a project that is not listed is left out.

The tokens are every token tied to a listed project on Lumen Loop, except those flagged as scams. Until January 2027 only tokens on a public token list were here, so many appeared at once. A token being here says whose it is, nothing about its value or safety.

## Projects

`status` is the project's operating status as its team or Lumen Loop staff stated it: one of `operating`, `paused`, `shut_down`, `acquired`, `became_another`, `unknown`. A project whose status no one has stated is `unknown`. `page` is its page on Lumen Loop, and `logo` is its logo's stable address there, present when it has a logo. Links are full URLs.

## Funding

A project's `funding` starts with one entry for its Stellar Community Fund awards: program `SCF`, the rounds it was awarded in, the total awarded, and a link to its Lumen Loop page, which lists each award. Every other entry is one award from another program, with the date it was announced, its amount and one public source, newest first, with its track when its program has one. The programs are SCF, Stellar Enterprise Fund, SDF grants, SDF treasury and liquidity. A marketing grant (track Marketing) is listed on its project but left out of report.md's program tallies.

## Relations

`related` lists a project's relations to listed projects, its own parts' relations to each other included. Both sides of a pair list the relation, each read from its own side: when a wallet is `part_of` a company, the company's file lists the wallet as `has_part`. `part` names the part of this project the relation is about, and `project_part` the part of the related project.

| Relation | Read from the other project | Meaning |
|---|---|---|
| `part_of` | `has_part` | Part of: structurally owned by the other project: an in-house product, SDK or internal program, or an outright acquisition; the other project is its parent. |
| `operated_by` | `operates` | Operated by: run by the other project without being owned by it: delegated or third-party operation, such as an Ambassador Chapter run by its Lead Org, or an independent DAO or protocol run by an outside team; the other project is not its parent. |
| `built_on` | `foundation_for` | Built on: runs on the other project's technology as its foundation. |
| `uses` | `used_by` | Uses: uses the other project's product or service without being built on it. |
| `integrates_with` | `integrates_with` | Integrates with: works together with the other project's product through an integration; the relation is two-way. |
| `fork_of` | `has_fork` | Fork of: started from a copy of the other project's code. |
| `partner_of` | `partner_of` | Partner of: works with the other project under a stated partnership. |
| `affiliated_with` | `affiliated_with` | Affiliated with: has a stated tie to the other project that no other relation names. |

## Parts

A part is a product, service, program, team, initiative or event series within a project. A part that has shut down has `status: shut_down`; a part without `status` is operating.

## `projects/<slug>.yaml`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "slug": {
      "type": "string",
      "description": "The file name and the key other files use for this project."
    },
    "name": {
      "type": "string"
    },
    "also_known_as": {
      "description": "Other names it goes by.",
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "type": {
      "description": "Its entity type slug. The roots are project, organisation, with sub-types below exactly one root. An entry with no assigned type is a project; one whose assigned type is no longer active has no type.",
      "type": "string"
    },
    "category": {
      "description": "Its category name.",
      "type": "string"
    },
    "tags": {
      "description": "Topic names, sorted.",
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "string"
      }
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
    "based_in": {
      "description": "The name of the country it is based in.",
      "type": "string"
    },
    "regions": {
      "description": "Names of the regions it serves, sorted.",
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "description": {
      "type": "string"
    },
    "tagline": {
      "description": "What it is in plain words, at most 60 characters.",
      "type": "string"
    },
    "page": {
      "type": "string",
      "description": "Its page on Lumen Loop."
    },
    "logo": {
      "description": "Its logo's stable address on Lumen Loop, which serves the current logo.",
      "type": "string"
    },
    "links": {
      "description": "Full URLs, by kind; a kind with no link is left out. instagram, tiktok and linktree hold the links on those hosts; other holds the rest.",
      "type": "object",
      "properties": {
        "website": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "x": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "github": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "discord": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "telegram": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "reddit": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "medium": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "youtube": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "linkedin": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "farcaster": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "docs": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "blog": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "other": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "instagram": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "tiktok": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "linktree": {
          "minItems": 1,
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "additionalProperties": false
    },
    "tokens": {
      "minItems": 1,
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
          "primary": {
            "description": "The token the project’s page on Lumen Loop leads with; left out on the others.",
            "type": "boolean",
            "const": true
          }
        },
        "required": [
          "code",
          "issuer"
        ],
        "additionalProperties": false
      }
    },
    "audits": {
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "auditor": {
            "type": "string"
          },
          "date": {
            "description": "When the report was published, YYYY-MM-DD.",
            "type": "string"
          },
          "url": {
            "description": "The report.",
            "type": "string"
          }
        },
        "additionalProperties": false
      }
    },
    "funding": {
      "description": "SCF first, then every other program, newest first.",
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "program": {
            "type": "string",
            "description": "The program's name: SCF for the Stellar Community Fund."
          },
          "rounds": {
            "description": "SCF only: the rounds the project was awarded in.",
            "minItems": 1,
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "track": {
            "description": "Every other program: the track within it, present when it has one; a Marketing grant is left out of report.md's program tallies.",
            "type": "string"
          },
          "date": {
            "description": "Every other program: when it was announced, YYYY, YYYY-MM or YYYY-MM-DD.",
            "type": "string"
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
            "description": "In US dollars. SCF: the total awarded. Every other program: the amount at announcement. Null when undisclosed, never 0."
          },
          "link": {
            "description": "SCF: the project's Lumen Loop page, which lists each award. Every other program: one public source.",
            "type": "string"
          }
        },
        "required": [
          "program",
          "amount_usd"
        ],
        "additionalProperties": false
      }
    },
    "parts": {
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "slug": {
            "type": "string",
            "maxLength": 80,
            "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
            "description": "The part slug, unique within its project."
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
            "description": "Present only when the part has shut down; a part without it is operating.",
            "type": "string",
            "const": "shut_down"
          },
          "tagline": {
            "description": "What the part is in plain words, at most 60 characters.",
            "type": "string"
          },
          "parent_part": {
            "description": "The slug of the part this one sits under in the same project.",
            "type": "string",
            "maxLength": 80,
            "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
          },
          "links": {
            "type": "object",
            "properties": {
              "website": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "x": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "github": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "discord": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "telegram": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "reddit": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "medium": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "youtube": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "linkedin": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "farcaster": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "docs": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "blog": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "other": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "instagram": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "tiktok": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "linktree": {
                "minItems": 1,
                "type": "array",
                "items": {
                  "type": "string"
                }
              }
            },
            "additionalProperties": false
          }
        },
        "required": [
          "slug",
          "name",
          "kind"
        ],
        "additionalProperties": false
      }
    },
    "related": {
      "description": "Its relations to other listed projects, read from this project: both files of a pair list it, each in its own direction.",
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "project": {
            "type": "string",
            "description": "The slug of the related project."
          },
          "relation": {
            "type": "string",
            "enum": [
              "part_of",
              "has_part",
              "operated_by",
              "operates",
              "built_on",
              "foundation_for",
              "uses",
              "used_by",
              "integrates_with",
              "fork_of",
              "has_fork",
              "partner_of",
              "affiliated_with"
            ]
          },
          "part": {
            "description": "The part of this project the relation is about, when it is one part.",
            "type": "string",
            "maxLength": 80,
            "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
          },
          "project_part": {
            "description": "The part of the related project the relation is about, when it is one part.",
            "type": "string",
            "maxLength": 80,
            "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
          }
        },
        "required": [
          "project",
          "relation"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "slug",
    "name",
    "status",
    "page"
  ],
  "additionalProperties": false
}
```

## `contracts/<slug>.yaml`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "project": {
      "type": "string",
      "description": "The slug of the project the contracts belong to."
    },
    "contracts": {
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "address": {
            "type": "string"
          },
          "label": {
            "type": "string"
          }
        },
        "required": [
          "address"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "project",
    "contracts"
  ],
  "additionalProperties": false
}
```
