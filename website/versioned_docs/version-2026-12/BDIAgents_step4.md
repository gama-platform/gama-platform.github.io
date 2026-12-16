---
title: "4. Emotions and personality"
---


This stage extends the gold-miner model with the BDI extension's emotion and personality features. The model declares a `joy` emotion and enables both features on each miner:

```gaml
global {
    emotion joy <- new_emotion("joy");
}

species miner skills: [moving] control: simple_bdi {
    bool use_emotions_architecture <- true;
    bool use_personality <- true;
}
```

When a miner perceives a mine that still contains gold, it records the mine location. In the same perception block, the model checks whether the miner has the `joy` emotion. If so, it adds the desire to share information; it then removes the current `find_gold` intention while keeping its desire, as in the earlier stages.

```gaml
perceive target: gold_mine where (each.quantity > 0) in: view_dist {
    focus id: mine_at_location var: location;
    ask myself {
        if (has_emotion(joy)) {
            write self.name + " is joyous";
            do add_desire(predicate: share_information, strength: 5.0);
        }
        do remove_intention(find_gold, false);
    }
}
```

This example enables the emotion and personality features and conditions a desire on `has_emotion(joy)`. For research context, see [Bourgais et al. (2017)](https://hal.archives-ouvertes.fr/hal-01573384/document).

The complete example is [`BDI tutorial 4.gaml`](https://github.com/gama-platform/gama/blob/main/gama.extension.bdi/models/Recipes/Using%20the%20BDI%20Architecture/models/Tutorial/BDI%20tutorial%204.gaml). Continue to [norms, obligations and enforcement](BDIAgents_step5).
