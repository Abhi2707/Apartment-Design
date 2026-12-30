# Apartment OOP Design

Object-oriented apartment model in TypeScript, with an ER diagram and a list of possible API endpoints.

## What's included

| File | Contents |
|---|---|
| `apartment.ts` | Classes for washrooms, rooms and apartments |
| `Apartment Er -Digram.pdf` | Entity relationship diagram |
| `Possible-End-Points.pdf` | Possible API endpoints |
| `RoughWork.pdf` | Rough design notes |

## Class design

```text
WashRoomSpecification
└── RoomSpecification
    └── Apartment
```

An `Apartment` takes a number, a size in square feet and a type such as `1 BHK` or `2 BHK`. The type sets the number of rooms and washrooms.

## Getting started

You need [Node.js](https://nodejs.org/) and TypeScript.

```bash
npm install -g typescript
tsc apartment.ts
node apartment.js
```

## Known issue

The check for three-room apartments compares against `2 BHK` instead of `3 BHK`, so room counts are not set for a `3 BHK` apartment.
