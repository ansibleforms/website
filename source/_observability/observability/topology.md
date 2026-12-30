---
layout: default
title: Topology
nav_order: 4
---

# Topology
{: .no_toc }

The controller nodes, the runners and the builders, and how each one is connected
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The graph

The controller nodes are on the left, the builders on the right and the runners below them. The line to each one is solid while it is connected and dashed while it is not. Drag the graph, zoom it or open it in full screen. It refreshes every 10 seconds, and **Refresh** asks every runner again. The search box keeps the runners and the builders whose card has the text, such as a name or a state.

---

## The details of a card

A click on a card shows what is known of it:

* Its state, and the reason when it is not connected
* Its version, marked when it is older than the controller's
* The jobs it runs now
* **Enabled** for a runner or a builder, which turns it on or off at once; one declared in the [config seed](../seed/) is changed there
* **Test connection** and a button to its page, for a user who may open that page

A runner or a builder that waits for approval is approved or rejected there, by a user who may do so.

---

## Adding a runner or a builder

An admin can add a runner from this page, and a user with the `manageBuilders` role option a builder. From 7.14.0 the latter also needs access to the connections settings (`showConnectionsSettings`). The dialogs are those of **Settings > Connections**.
