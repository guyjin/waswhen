# Current Project

## What we are building
We are building a local-first web application showing how long it's been since events happened, on a single unified timeline. Events carry a required type and subject, plus optional freeform tags, and users filter the timeline by these instead of switching between separate timelines. Each event can have linked content viewable either as a tooltip, a modal pop-up, or a link to a new page.

The larger purpose of this is to try to give users more context to the events of today in relation to what has come before.  The trend toward shorter and shorter attention spans can make it difficult to take measured approach to events and happenings in a larger context.  The idea is to give a visual representation of events and help users see more.

## What good looks like
Success will be a usable UI with storage in the browser with the possibility of adding syncing capability later.  Success will be the user being able to generate, edit, view, and filter events on the timeline by type, subject, and tags. The use of web standards is important and where possible using modularity to avoid duplicating effort.

See `docs/superpowers/specs/2026-09-27-single-timeline-tags-design.md` for the full design.

## Storage
Use IndexedDB for all persistent storage. Do not use localStorage. IndexedDB handles structured data, larger storage limits, and async access — better fit for timeline/event data and future sync capability.

## What to avoid

Avoid using frameworks wherever possible.  Once of the goals here from a development perspective is to keep the html separate from the javascript separate from the css whenever we can.  
