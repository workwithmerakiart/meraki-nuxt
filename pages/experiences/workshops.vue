<template>
  <div class="experiences--workshops">
    <ExperiencesBlockOne v-bind="blockOneData" />
    <ExperiencesBlockTwo v-bind="blockTwoData" />
    <div class="pt-5 pb-8">
      <ImageTilesBlock
        :title="'Our Workshops'"
        :tiles="sortedWorkshopTiles"
        categoryLabel="WORKSHOPS"
        @add-to-cart="addWorkshopToCart"
      />
    </div>
    <WorkshopsCtaBlock :beacon-url="workshopsBeaconUrl" />
  </div>
</template>

<script setup>
import {
  CalendarDaysIcon,
  ClockIcon,
  MapPinIcon,
} from "@heroicons/vue/24/outline";
import { useCartStore } from '~/stores/cart'
import { computed } from 'vue'
import { useRuntimeConfig } from '#imports'
import WorkshopsCtaBlock from '~/components/WorkshopsCtaBlock.vue'
import { usePageSeo } from '~/composables/usePageSeo'

usePageSeo({
  title: "Workshops: Art Workshops in Dubai | Meraki Art Studio",
  description:
    "Guided, hands-on art workshops in Dubai with premium materials and expert mentors. One-time sessions for friends, families and visitors. See dates and book.",
  image: "/images/block3_workshops.webp",
})

const workshopsBeaconUrl = computed(() => {
  try {
    return String(useRuntimeConfig().public?.workshopsBeaconUrl || '').trim()
  } catch {
    return ''
  }
})

const blockOneData = {
  image:
    "/images/workshops/workshops_block2.webp",
  title: "Workshops",
  tagline: "Create, Explore, Evolve.",
  description:
    "Meraki Art Studio offers Dubai's most thoughtfully curated workshops and courses.",
};

const blockTwoData = {
  image:
    "/images/workshops/workshops_block2.webp",
  title: "",
  description:
    "Whether you're seeking a fun outing or building mastery, every experience is hands-on, inspiring, and curated to help you unlock your artistic potential. Choose from one-time sessions perfect for tourists, families, and friends looking for memorable fun, or embark on multi-day courses tailored for aspiring artists ready to deepen their skills. Every workshop is guided by passionate mentors, using premium materials.",
};

const workshopsData = [
  {
    title: "Our Workshops",
    // NOTE: `sessions` carries machine-readable ISO times (Dubai, +04:00) used to
    // create Google Calendar events after payment. Multi-day courses list one
    // entry per session day. Keep these in sync with the displayed date/time above.
    sections: [
      {
        id: "vision-board-2027-01-03",
        badge: "THE NEW YEAR EDIT",
        image: "/images/workshops/vision-board.jpeg",
        title: "Vision Board Workshop",
        price: "100 AED",
        vat: true,
        vatValue: 5,
        dateTs: Date.parse('2027-01-03T00:00:00Z'),
        sessions: [
          { startISO: "2027-01-03T15:00:00+04:00", endISO: "2027-01-03T17:00:00+04:00" },
        ],
        sections: [
          {
            icon: CalendarDaysIcon,
            text: "Sunday, 3 January 2027",
          },
          {
            icon: ClockIcon,
            text: "3:00 PM – 5:00 PM",
          },
          {
            icon: MapPinIcon,
            text: "Meraki Art Studio, Al Quoz 3, Dubai",
          },
        ],
        modal: true,
        modalContent: {
          title: "Vision Board Workshop",
          dates: "Sunday, 3 January 2027",
          time: "3:00 PM – 5:00 PM",
          location: "Meraki Art Studio, Al Quoz 3, Dubai",
          price: "100 AED",
          vat: true,
          vatValue: 5,
          registerText: "Book Now",
          imageSrc: "/images/workshops/vision-board.jpeg",
          imageCaption: "Vision Board Workshop at Meraki Art Studio",
          content: "<p>Start 2027 with intention! Create your own vision board using inspiring images, affirmations, meaningful words and creative materials. Explore your personal goals, visualise your dreams and put together a beautiful board representing everything you want to achieve in the year ahead.</p><p><strong>Includes:</strong></p><ul class='list-disc pl-5 space-y-1'><li>Vision board materials</li><li>Magazines, images and creative stationery</li><li>Guided vision-setting activity</li><li>Finished vision board to take home</li><li>Complimentary drink</li></ul>",
        },
      },
      {
        id: "vision-board-2027-01-10",
        badge: "THE NEW YEAR EDIT",
        image: "/images/workshops/vision-board.jpeg",
        title: "Vision Board Workshop",
        price: "100 AED",
        vat: true,
        vatValue: 5,
        dateTs: Date.parse('2027-01-10T00:00:00Z'),
        sessions: [
          { startISO: "2027-01-10T15:00:00+04:00", endISO: "2027-01-10T17:00:00+04:00" },
        ],
        sections: [
          {
            icon: CalendarDaysIcon,
            text: "Sunday, 10 January 2027",
          },
          {
            icon: ClockIcon,
            text: "3:00 PM – 5:00 PM",
          },
          {
            icon: MapPinIcon,
            text: "Meraki Art Studio, Al Quoz 3, Dubai",
          },
        ],
        modal: true,
        modalContent: {
          title: "Vision Board Workshop",
          dates: "Sunday, 10 January 2027",
          time: "3:00 PM – 5:00 PM",
          location: "Meraki Art Studio, Al Quoz 3, Dubai",
          price: "100 AED",
          vat: true,
          vatValue: 5,
          registerText: "Book Now",
          imageSrc: "/images/workshops/vision-board.jpeg",
          imageCaption: "Vision Board Workshop at Meraki Art Studio",
          content: "<p>Start 2027 with intention! Create your own vision board using inspiring images, affirmations, meaningful words and creative materials. Explore your personal goals, visualise your dreams and put together a beautiful board representing everything you want to achieve in the year ahead.</p><p><strong>Includes:</strong></p><ul class='list-disc pl-5 space-y-1'><li>Vision board materials</li><li>Magazines, images and creative stationery</li><li>Guided vision-setting activity</li><li>Finished vision board to take home</li><li>Complimentary drink</li></ul>",
        },
      },
      {
        badge: "THE MAHJONG EDIT",
        image: "/images/workshops/mahjong-intro.jpeg",
        title: "Mahjong Intro Workshop",
        price: "120 AED",
        vat: true,
        vatValue: 5,
        dateTs: Date.parse('2027-01-17T00:00:00Z'),
        sessions: [
          { startISO: "2027-01-17T11:00:00+04:00", endISO: "2027-01-17T13:00:00+04:00" },
        ],
        sections: [
          {
            icon: CalendarDaysIcon,
            text: "Sunday, 17 January 2027",
          },
          {
            icon: ClockIcon,
            text: "11:00 AM – 1:00 PM",
          },
          {
            icon: MapPinIcon,
            text: "Meraki Art Studio, Al Quoz 3, Dubai",
          },
        ],
        modal: true,
        modalContent: {
          title: "Mahjong Intro Workshop",
          dates: "Sunday, 17 January 2027",
          time: "11:00 AM – 1:00 PM",
          location: "Meraki Art Studio, Al Quoz 3, Dubai",
          price: "120 AED",
          vat: true,
          vatValue: 5,
          registerText: "Book Now",
          imageSrc: "/images/workshops/mahjong-intro.jpeg",
          imageCaption: "Mahjong Intro Workshop at Meraki Art Studio",
          content: "<p>Curious about Mahjong? Join us for a fun and interactive introduction to this timeless tile game. Learn about the different tiles, understand the basic rules and combinations, and enjoy a guided game in a relaxed, social setting.</p><p>No previous experience required!</p><p><strong>Includes:</strong></p><ul class='list-disc pl-5 space-y-1'><li>Introduction to Mahjong tiles</li><li>Basic rules and combinations</li><li>Guided gameplay</li><li>Mahjong sets and materials</li><li>Complimentary drink</li></ul>",
        },
      },
      {
        badge: "THE LEATHER EDIT",
        image: "/images/workshops/leather-journal.jpeg",
        title: "Leather Journal Workshop",
        price: "225 AED",
        vat: true,
        vatValue: 5,
        dateTs: Date.parse('2027-01-17T00:00:00Z'),
        sessions: [
          { startISO: "2027-01-17T15:00:00+04:00", endISO: "2027-01-17T17:00:00+04:00" },
        ],
        sections: [
          {
            icon: CalendarDaysIcon,
            text: "Sunday, 17 January 2027",
          },
          {
            icon: ClockIcon,
            text: "3:00 PM – 5:00 PM",
          },
          {
            icon: MapPinIcon,
            text: "Meraki Art Studio, Al Quoz 3, Dubai",
          },
        ],
        modal: true,
        modalContent: {
          title: "Leather Journal Workshop",
          dates: "Sunday, 17 January 2027",
          time: "3:00 PM – 5:00 PM",
          location: "Meraki Art Studio, Al Quoz 3, Dubai",
          price: "225 AED",
          vat: true,
          vatValue: 5,
          registerText: "Book Now",
          imageSrc: "/images/workshops/leather-journal.jpeg",
          imageCaption: "Leather Journal Workshop at Meraki Art Studio",
          content: "<p>Create a journal that’s uniquely yours! Personalise your own leather journal through stamping, decorative charms and creative embellishments. Choose your favourite details and design a beautiful keepsake that reflects your personality and style.</p><p><strong>Includes:</strong></p><ul class='list-disc pl-5 space-y-1'><li>Leather journal</li><li>Personalisation and stamping</li><li>Decorative charms and embellishments</li><li>All creative materials</li><li>Complimentary drink</li></ul>",
        },
      },
      {
        badge: "THE TEXTILE EDIT",
        image: "/images/workshops/kinusaiga-workshop.jpeg",
        title: "Kinusaiga Workshop",
        price: "175 AED",
        vat: true,
        vatValue: 5,
        dateTs: Date.parse('2027-01-23T00:00:00Z'),
        sessions: [
          { startISO: "2027-01-23T15:00:00+04:00", endISO: "2027-01-23T17:00:00+04:00" },
        ],
        sections: [
          {
            icon: CalendarDaysIcon,
            text: "Saturday, 23 January 2027",
          },
          {
            icon: ClockIcon,
            text: "3:00 PM – 5:00 PM",
          },
          {
            icon: MapPinIcon,
            text: "Meraki Art Studio, Al Quoz 3, Dubai",
          },
        ],
        modal: true,
        modalContent: {
          title: "Kinusaiga Workshop",
          dates: "Saturday, 23 January 2027",
          time: "3:00 PM – 5:00 PM",
          location: "Meraki Art Studio, Al Quoz 3, Dubai",
          price: "175 AED",
          vat: true,
          vatValue: 5,
          registerText: "Book Now",
          imageSrc: "/images/workshops/kinusaiga-workshop.jpeg",
          imageCaption: "Kinusaiga Workshop at Meraki Art Studio",
          content: "<p>Discover Kinusaiga, a beautiful Japanese art form that transforms fabric pieces into intricate works of art. Explore fabric patchwork using different colours, patterns and textures to create your own unique, textured artwork.</p><p><strong>Includes:</strong></p><ul class='list-disc pl-5 space-y-1'><li>Fabric pieces in different colours and patterns</li><li>Art board and materials</li><li>Guided instruction</li><li>Finished artwork to take home</li><li>Complimentary drink</li></ul>",
        },
      },
    ],
  },
];

const sortedWorkshopTiles = computed(() => {
  const tiles = workshopsData.flatMap(section => section.sections || [])
  // Sort earliest first; missing dates go last
  return tiles.slice().sort((a, b) => {
    const ta = Number(a.dateTs || 0)
    const tb = Number(b.dateTs || 0)
    if (!ta) return 1
    if (!tb) return -1
    return ta - tb
  })
})

const cartStore = useCartStore()

function addWorkshopToCart(payload) {
  // payload comes from ImageTilesBlock emit. Prefer explicit checkoutPayload in modalContent.
  const sku = payload?.sku || payload?.checkoutPayload?.sku || payload?.id || payload?.title
  const title = payload?.title || payload?.checkoutPayload?.title || 'Workshop'
  const currency = payload?.currency || payload?.checkoutPayload?.currency || 'AED'

  // Price can be in multiple forms: unitAmount/priceMajor or string like "150 AED"
  const unitAmount =
    Number(payload?.unitAmount ?? payload?.priceMajor ?? payload?.checkoutPayload?.unitAmount ?? payload?.checkoutPayload?.priceMajor ?? 0) ||
    (typeof payload?.price === 'string' ? Number(String(payload.price).match(/([0-9]+(?:\.[0-9]+)?)/)?.[1] || 0) : 0) ||
    (typeof payload?.checkoutPayload?.price === 'string' ? Number(String(payload.checkoutPayload.price).match(/([0-9]+(?:\.[0-9]+)?)/)?.[1] || 0) : 0)

  const image = payload?.image || payload?.imageSrc || payload?.modalContent?.imageSrc || payload?.checkoutPayload?.image || payload?.modalContent?.image

  if (!sku || !unitAmount) return

  const vatEnabled = payload?.vat ?? payload?.checkoutPayload?.vat
  const vatValue = payload?.vatValue ?? payload?.checkoutPayload?.vatValue

  cartStore.add({
    type: 'workshop',
    id: sku,
    sku,
    title,
    image,
    priceMajor: unitAmount,
    currency,
    vat: vatEnabled !== undefined ? !!vatEnabled : true,
    vatValue: vatValue !== undefined ? Number(vatValue) : 5,
    vatIncluded: false,
    variantKey: payload?.variantKey || payload?.checkoutPayload?.variantKey || null,
    meta: {
      flowType: 'Workshops',
      kind: 'workshop',
      dates: payload?.dates || payload?.modalContent?.dates,
      time: payload?.time || payload?.modalContent?.time,
      location: payload?.location || payload?.modalContent?.location,
      // Machine-readable session times (Dubai) so the Stripe webhook can create
      // one Google Calendar event per session day after payment succeeds.
      sessions: Array.isArray(payload?.sessions) ? payload.sessions : [],
    },
  }, 1)

  if (process.client) {
    window.dispatchEvent(new CustomEvent('open-cart'))
  }
}

const eventBlockData = {
  title: "SOULFUSION PAINT YOGA",
  dateShort: "20 Sun, Nov 2022",
  subtitle: "The Art of SoulFusion Yoga.",
  date: "Sunday, 20 November 2022",
  time: "13:00-14:15",
  description:
    "Come flow with @soulfusionwithamira through a grounding sequence, brought alive by a soul-mending playlist... while painting your own chakra-centred canvas you can take home!",
  imageUrl:
    "https://wildpainthouse.com/public/uploads/events/Soulfusion%20Paint%20Yoga_1672311937.JPG",
};

const imageStackData = {
  title: "The Pop Up Grocer Fund",
  description: [
    "Every store pays it forward. We contribute a portion of total product sales to our Fund, through which we further support founders\u2014those that are under-resourced and underrepresented\u2014and their creations, with a combination of cash and services.",
    "Are you a founder that qualifies?",
  ],
  button: "Apply for The Fund",
  imageStack: [
    {
      badge: ["Leanne Viola", "Whims"],
      image:
        "https://images.unsplash.com/photo-1633332755192-727a05c4013d?w=400&h=500&fit=crop",
    },
    {
      badge: ["John Smith", "GreenTech"],
      image:
        "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&h=500&fit=crop",
    },
    {
      badge: ["Sarah Johnson", "EcoStart"],
      image:
        "https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=400&h=500&fit=crop",
    },
    {
      badge: ["Carlos Diaz", "Urban Earth"],
      image:
        "https://images.unsplash.com/photo-1623366302587-b38b1ddaefd9?w=400&h=500&fit=crop",
    },
    {
      badge: ["Mina Patel", "FreshRise"],
      image:
        "https://images.unsplash.com/photo-1635995554625-6c1deba1732e?w=400&h=500&fit=crop",
    },
    {
      badge: ["Olivia Brown", "Bright & Co"],
      image:
        "https://images.unsplash.com/photo-1517841905240-472988babdf9?w=400&h=500&fit=crop",
    },
    {
      badge: ["Ravi Kumar", "SpiceBloom"],
      image:
        "https://plus.unsplash.com/premium_photo-1689539137236-b68e436248de?w=400&h=500&fit=crop",
    },
  ],
};
</script>
