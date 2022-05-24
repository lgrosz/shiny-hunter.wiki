This page documents a successful Shaymin Hunt. For me this hunt was very quick
after I got the program working... In fact, it only took 22 resets.

# Descriptor

The following descriptor was used for this hunt:
```
{
  "descriptor": {
    "resolvers": [
      [
        [
          6269,
          532
        ],
        [
          0.39215686274509803,
          0.6078431372549019,
          1
        ]
      ],
      [
        [
          6190,
          542
        ],
        [
          1,
          0.5764705882352941,
          0.5411764705882353
        ]
      ],
      [
        [
          5284,
          1505
        ],
        [
          1,
          1,
          1
        ]
      ],
      [
        [
          5276,
          1035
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
          844
        ],
        [
          0.9450980392156862,
          0.4666666666666667,
          0.40784313725490196
        ]
      ]
    ],
    "pick_delay": 0.5023732869885862,
    "expected_pick": [
      [
        5319,
        1067
      ],
      [
        0.7647058823529411,
        0.8470588235294118,
        0.42745098039215684
      ]
    ],
    "colormodel": "rgb",
    "scalars": [],
    "variance": 0.1,
    "version": "0.1.1"
  }
}
```

The resolvers are equivalent to:
- The water in the overworld behind the peninsula
- The hat of the player when first interacting with Shaymin
- The text box when first interacting with Shaymin
- The white screen of overworld-battle screen transition
- The front of the hat when the player slides into the battle
  scene

The expected pick was the green patch of tuft above Shaymin's
forehead.

The colormodel and variances were rather arbitrary. I ran
`shinyhunter variance` on the Shaymin graphics on
[serebii.net's
swsh-dex](https://www.serebii.net/pokedex-swsh/shaymin/).
While these do not give actual colors, it gave me an
approximate variance to go off of.

# The Hunt
The hunt was ran with with the default descriptor with no
overrides. Here are some visual results...

![Hue by Encounter chart for the very short hunt](./assets/shaymin-hunt/hue_v_encounter.png)

![Variance scatter plot with sphere around the allowed values](./assets/shaymin-hunt/variance_scatter.png)

[Raw hunt data](./assets/shaymin-hunt/cli-execute_20220519-182531.json)

There's not much interesting here since it was such a short
hunt. It can be seen that the non-shiny hues vary a little bit. This is due to
the poor framerate that I experience in OBS and the poor framerate which
results from gdk pixbuf reading. This is why having an appropriate variance
value is important.

