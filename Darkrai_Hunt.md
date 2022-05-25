This page documents a successful Darkrai Hunt. This hunt took a few days and I
encountered quite a few false positives which made a bit of a difference. This
hunt was successful after just over 3000 resets.

# Descriptor

The following descriptor was used originally:
```
{
  "resolvers": [
    [
      [
        4822,
        634
      ],
      [
        0.16470588235294117,
        0.16470588235294117,
        0.16470588235294117
      ]
    ],
    [
      [
        4474,
        606
      ],
      [
        0,
        0,
        0
      ]
    ],
    [
      [
        6113,
        1544
      ],
      [
        0.16470588235294117,
        0.7490196078431373,
        0.01568627450980392
      ]
    ],
    [
      [
        6170,
        1525
      ],
      [
        1,
        0.4470588235294118,
        0.023529411764705882
      ]
    ],
    [
      [
        6219,
        1528
      ],
      [
        0.00392156862745098,
        0.611764705882353,
        1
      ]
    ],
    [
      [
        4917,
        907
      ],
      [
        1,
        0.8352941176470589,
        0
      ]
    ],
    [
      [
        4649,
        1452
      ],
      [
        0.3686274509803922,
        1,
        0.21568627450980393
      ]
    ],
    [
      [
        5843,
        1179
      ],
      [
        0.25882352941176473,
        0.27058823529411763,
        0.3607843137254902
      ]
    ],
    [
      [
        5805,
        1480
      ],
      [
        1,
        1,
        1
      ]
    ],
    [
      [
        4492,
        681
      ],
      [
        1,
        1,
        1
      ]
    ],
    [
      [
        5012,
        851
      ],
      [
        0.8392156862745098,
        0.3764705882352941,
        0.27450980392156865
      ]
    ]
  ],
  "pick_delay": 2.553222466027364,
  "expected_pick": [
    [
      5298,
      985
    ],
    [
      0.803921568627451,
      0.33725490196078434,
      0.16862745098039217
    ]
  ],
  "colormodel": "rgb",
  "scalars": [],
  "variance": 0.1,
  "version": "0.1.1"
}
```

The resolvers are equivalent to:
- The switch homescreen background
- The blackscreen after opening the game
- The next three are equivalent to the 3 jumping starter shilouettes on the
  loading screen
- The Pokemon logo text color
- A foreground tree tip in Moonview arena
- Darkrai model color
- The text box when interacting with Darkrai
- The white screen transition when entering Darkrai battle
- The trainer's hat as he pans into view

The expected pick was the front of Darkrai's "chin".

I realized after a while that I seemed to be getting false positives quite
often with a "brown" color. I thought this could be related to a poor color
pick that may have been too close to the edge of Darkrai. The thought was that
due to framerate issues caused by OBS and GDK pixbuf reads, sometimes there
would be enough framerate drops where the pick would grab the background color
instead of Darkrai. I made a new descriptor in an attempt to alleviate this,
and I caught Darkrai shortly after, so it is unsure if it solved the issue or
not. The second descriptor is as follows:

```
{
  "resolvers": [
    [
      [
        4822,
        634
      ],
      [
        0.16470588235294117,
        0.16470588235294117,
        0.16470588235294117
      ]
    ],
    [
      [
        4474,
        606
      ],
      [
        0,
        0,
        0
      ]
    ],
    [
      [
        6113,
        1544
      ],
      [
        0.16470588235294117,
        0.7490196078431373,
        0.01568627450980392
      ]
    ],
    [
      [
        6170,
        1525
      ],
      [
        1,
        0.4470588235294118,
        0.023529411764705882
      ]
    ],
    [
      [
        6219,
        1528
      ],
      [
        0.00392156862745098,
        0.611764705882353,
        1
      ]
    ],
    [
      [
        4917,
        907
      ],
      [
        1,
        0.8352941176470589,
        0
      ]
    ],
    [
      [
        4649,
        1452
      ],
      [
        0.3686274509803922,
        1,
        0.21568627450980393
      ]
    ],
    [
      [
        5843,
        1179
      ],
      [
        0.25882352941176473,
        0.27058823529411763,
        0.3607843137254902
      ]
    ],
    [
      [
        5805,
        1480
      ],
      [
        1,
        1,
        1
      ]
    ],
    [
      [
        4492,
        681
      ],
      [
        1,
        1,
        1
      ]
    ],
    [
      [
        5012,
        851
      ],
      [
        0.8392156862745098,
        0.3764705882352941,
        0.27450980392156865
      ]
    ]
  ],
  "pick_delay": 2.4788808479206637,
  "expected_pick": [
    [
      5304,
      977
    ],
    [
      0.8549019607843137,
      0.35294117647058826,
      0.1843137254901961
    ]
  ],
  "colormodel": "rgb",
  "scalars": [],
  "variance": 0.1,
  "version": "0.1.1"
}
```

The colormodel and variances were arbitrary. I ran `shinyhunter variance` on
the Darkrai graphics on [serebii.net's
swsh-dex](https://www.serebii.net/pokedex-swsh/darkrai/).

# The Hunt
The hunt was ran with with the default descriptor with no
overrides. Here are some visual results...

![Hue by Encounter charts. One subplot for each descriptor.](./assets/darkrai-hunt/hue_v_encounter.png)

![Variance scatter plot with sphere for each descriptor.](./assets/darkrai-hunt/variance_scatter.png)

[Raw hunt data](./assets/darkrai-hunt/cli-execute_*.json)

