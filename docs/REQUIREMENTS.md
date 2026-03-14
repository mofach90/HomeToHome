# HomeToHome - Requirements Document

## Problem Statement

People with belongings in multiple locations (expats, students, remote workers, digital nomads) forget what items they have at each place. This leads to:
- Overpacking when traveling
- Buying duplicates
- Not knowing what to wear/use at a location
- Frustration when trying to remember what's where

Existing wardrobe/closet apps assume a single location and don't solve this problem.

## Target Users

**Primary:** Anyone with belongings in multiple locations
- Expats traveling between home country and residence
- Students with items at home and dorm/apartment
- Remote workers splitting time between locations
- Digital nomads with belongings in multiple cities

## MVP Scope

### Core Features (Priority Order)
1. **Remote browsing** - See what's at any location from anywhere
2. **Easy capture** - Add items quickly via photo upload
3. **Multi-location management** - Organize items by location

### Future Features (Post-MVP)
4. Visual clarity (3D-like view)
5. Smart suggestions (AI recommendations)
6. Wear logging (track what you wore)
7. Outfit preview (visualize combinations)

## Functional Requirements

### Authentication
| ID | Requirement |
|----|-------------|
| AUTH-1 | User can sign up with email |
| AUTH-2 | User can log in |
| AUTH-3 | User can log out |

### Location Management
| ID | Requirement |
|----|-------------|
| LOC-1 | User can add a new location |
| LOC-2 | User can view all their locations |
| LOC-3 | User can edit a location (name, description) |
| LOC-4 | User can delete a location |

### Item Management
| ID | Requirement |
|----|-------------|
| ITEM-1 | User can add an item to a location (with photo) |
| ITEM-2 | User can view all items at a location |
| ITEM-3 | User can edit an item (details, photo) |
| ITEM-4 | User can delete an item |
| ITEM-5 | User can move an item from one location to another |
| ITEM-6 | User can search/filter items across all locations |

## Non-Functional Requirements

| Priority | Requirement | Notes |
|----------|-------------|-------|
| 1 | Free to run | Use free tiers for hosting and services |
| 2 | Speed | Fast loading, responsive UI |
| 3 | Privacy | User data is isolated, secure authentication |

## Constraints & Assumptions

### Constraints
- Web-first approach (mobile app is future scope)
- No budget for paid services in MVP
- Solo developer (learning project)

### Assumptions
- Users have a smartphone to take photos of items
- Users have internet access when using the app
- Most users will have 2-5 locations

## Data Model (Conceptual)

```
User
 └── Location (name, description, created_at)
      └── Item (name, photo_url, category, notes, created_at)
```

## Success Metrics

- User can add a location and items in under 2 minutes
- User can find any item in under 10 seconds
- App loads in under 3 seconds

---

*Document created: 2026-03-14*
*Version: 0.1 (Draft)*
