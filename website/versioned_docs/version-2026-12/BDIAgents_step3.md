---
title: "3. Social relations and information sharing"
---


This stage adds social links between miners and a plan for sharing information about mines. A social link records one agent's relation to another through values for `liking`, `dominance`, `solidarity`, `familiarity` and `trust`. These values belong to the link from one agent to another; they do not imply a reciprocal link with the same values.

The miner model creates or updates links while perceiving nearby miners. In this example, the `liking` value is calculated from the color difference between the two miners:

```gaml
perceive target: miner in: view_dist {
    socialize liking: 1 - point(my_color.red, my_color.green, my_color.blue)
        distance_to point(myself.my_color.red, myself.my_color.green, myself.my_color.blue) / 255;
}
```

When a miner perceives a non-empty gold mine, it records the location and adds the `share_information` desire. The `share_information_to_friends` plan then selects agents whose social link has a positive `liking` value and adds the known occupied and empty mine beliefs directly to those agents' belief bases. The model uses `liking` for this selection; it does not use `trust` to decide which miners receive information.

```gaml
plan share_information_to_friends intention: share_information instantaneous: true {
    list<miner> my_friends <- list<miner>((social_link_base where (each.liking > 0)) collect each.agent);
    loop known_gold_mine over: get_beliefs_with_name(mine_at_location) {
        ask my_friends {
            do add_directly_belief(known_gold_mine);
        }
    }
    loop known_empty_gold_mine over: get_beliefs_with_name(empty_mine_location) {
        ask my_friends {
            do add_directly_belief(known_empty_gold_mine);
        }
    }
    do remove_intention(share_information, true);
}
```

Social links are also used in research on agent communication and interaction. The source model for this stage is [`BDI tutorial 3.gaml`](https://github.com/gama-platform/gama/blob/main/gama.extension.bdi/models/Recipes/Using%20the%20BDI%20Architecture/models/Tutorial/BDI%20tutorial%203.gaml). Continue to [emotions and personality](BDIAgents_step4).
