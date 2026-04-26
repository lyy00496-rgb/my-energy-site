<script setup>
import emailjs from "@emailjs/browser";
import { ref } from "vue";

const productTabs = [
  {
    key: "aio",
    name: "AIO Series",
    subtitle: "All-Liquid-Cooled Home ESS",
    image: "/product-aio.jpg.jpg",
    extraImages: ["/product-aio1.jpg.jpg"],
    points: [
      "Industry-first liquid cooling architecture",
      "Cooling performance is 25x better than air cooling",
      "Stable operation in extreme climates from -20C to 55C",
      ">=8000 cycles for long-term durability",
    ],
  },
  {
    key: "elebox",
    name: "ELEBOX Series",
    subtitle: "Stackable Home Battery Platform",
    image: "/product-elebox.jpg.jpg",
    extraImages: ["/product-elebox1.jpg.jpg"],
    points: [
      "Modular stack design for fast installation",
      "Flexible capacity scaling for different households",
      "Compatible with mainstream inverter brands",
      ">=8000 cycles for dependable daily usage",
    ],
  },
  {
    key: "eleshell",
    name: "ELESHELL Series",
    subtitle: "Wall/Floor Battery System",
    image: "/product-eleshell.jpg.jpg",
    extraImages: [
      "/product-eleshell1.jpg.jpg",
      "/product-eleshell2.jpg.jpg",
      "/product-eleshell3.jpg.jpg",
    ],
    points: [
      "Slim industrial profile for premium modern homes",
      "Wall-mounted or floor-standing deployment",
      "Expandable up to 16 units in parallel",
      ">=8000 cycles for long-life operation",
    ],
  },
];

const activeTab = ref("aio");

const manufacturingImages = ["/2025-画册_03.jpg", "/2025-画册_04.jpg", "/2025-画册_05.jpg"];
const lifestyleImages = ["/2025-画册_09.jpg", "/2025-画册_10.jpg", "/2025-画册_11.jpg"];

const countries = [
  "United States",
  "Brazil",
  "Germany",
  "Canada",
  "Mexico",
  "Chile",
  "Colombia",
  "Argentina",
  "Australia",
  "United Kingdom",
  "France",
  "Spain",
  "Italy",
  "Other",
];

const formRef = ref(null);
const isSubmitting = ref(false);
const submitStatus = ref("idle");
const submitMessage = ref("");

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

const handleSubmit = async () => {
  if (!formRef.value) return;

  const formData = new FormData(formRef.value);
  const name = String(formData.get("name") || "").trim();
  const email = String(formData.get("email") || "").trim();
  const message = String(formData.get("message") || "").trim();
  const honey = String(formData.get("company") || "").trim();

  if (honey) {
    submitStatus.value = "error";
    submitMessage.value = "Spam check failed. Please refresh and try again.";
    return;
  }

  if (!name || !email || !message) {
    submitStatus.value = "error";
    submitMessage.value = "Please fill in Name, Email, and Message.";
    return;
  }

  if (!emailRegex.test(email)) {
    submitStatus.value = "error";
    submitMessage.value = "Please enter a valid email address.";
    return;
  }

  const serviceId = import.meta.env.VITE_EMAILJS_SERVICE_ID;
  const templateId = import.meta.env.VITE_EMAILJS_TEMPLATE_ID;
  const publicKey = import.meta.env.VITE_EMAILJS_PUBLIC_KEY;

  if (!serviceId || !templateId || !publicKey) {
    submitStatus.value = "error";
    submitMessage.value = "Email service is not configured yet. Please add EmailJS env values.";
    return;
  }

  try {
    isSubmitting.value = true;
    submitStatus.value = "idle";
    submitMessage.value = "";

    await emailjs.sendForm(serviceId, templateId, formRef.value, { publicKey });

    submitStatus.value = "success";
    submitMessage.value = "Thanks! Your inquiry has been sent. We will contact you soon.";
    formRef.value.reset();
  } catch (error) {
    submitStatus.value = "error";
    submitMessage.value = "Submission failed. Please try again or contact us directly by email.";
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-slate-100">
    <div
      class="fixed inset-0 -z-10 bg-[radial-gradient(circle_at_20%_20%,rgba(59,130,246,0.18),transparent_35%),radial-gradient(circle_at_80%_10%,rgba(6,182,212,0.14),transparent_35%),linear-gradient(180deg,#020617_0%,#020617_100%)]"
    ></div>

    <header class="sticky top-0 z-50 border-b border-slate-800/70 bg-slate-950/75 backdrop-blur-xl">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div>
          <p class="text-xs uppercase tracking-[0.24em] text-cyan-300">Ninghua Times New Energy</p>
          <h1 class="text-lg font-semibold tracking-wide text-white">BETTENERGY</h1>
        </div>
        <a
          href="#inquiry"
          class="rounded-full border border-cyan-400/60 bg-cyan-400/10 px-5 py-2 text-sm font-semibold text-cyan-200 transition hover:bg-cyan-300/20"
        >
          Get a Free Quote
        </a>
      </div>
    </header>

    <main>
      <section class="mx-auto grid max-w-7xl gap-8 px-4 pb-14 pt-10 sm:px-6 lg:grid-cols-2 lg:items-center lg:px-8 lg:pt-16">
        <div>
          <p class="inline-flex rounded-full border border-cyan-400/30 bg-cyan-400/10 px-4 py-1 text-xs font-semibold uppercase tracking-[0.2em] text-cyan-200">
            Founded in 2017 | 8+ Years Manufacturing Experience
          </p>
          <h2 class="mt-5 text-4xl font-semibold leading-tight text-white sm:text-5xl">
            Power Your Home, <span class="text-cyan-300">Independently.</span>
          </h2>
          <p class="mt-4 max-w-2xl text-base leading-7 text-slate-300 sm:text-lg">
            BETTENERGY delivers industrial-grade residential storage with industry-first liquid cooling. The thermal
            system performs 25x stronger than traditional air cooling and supports stable output from -20C to 55C.
          </p>
          <div class="mt-8 flex flex-wrap gap-3">
            <a
              href="#products"
              class="rounded-full bg-cyan-400 px-6 py-3 text-sm font-semibold text-slate-950 transition hover:bg-cyan-300"
            >
              Explore Product Lines
            </a>
            <a
              href="#inquiry"
              class="rounded-full border border-slate-700 bg-slate-900/70 px-6 py-3 text-sm font-semibold text-slate-200 transition hover:border-cyan-400/50 hover:text-cyan-200"
            >
              Contact Sales Team
            </a>
          </div>
          <div class="mt-8 grid gap-3 text-xs uppercase tracking-wide text-slate-400 sm:grid-cols-3">
            <span class="rounded-xl border border-slate-800 bg-slate-900/60 px-4 py-3 text-center">25x Cooling Power</span>
            <span class="rounded-xl border border-slate-800 bg-slate-900/60 px-4 py-3 text-center">>=8000 Cycles</span>
            <span class="rounded-xl border border-slate-800 bg-slate-900/60 px-4 py-3 text-center">CE/TUV Certified</span>
          </div>
        </div>

        <div class="overflow-hidden rounded-3xl border border-slate-800 bg-slate-900 shadow-2xl shadow-cyan-500/10">
          <img src="/hero.jpg.jpg" alt="BETTENERGY smart home energy hero scene" class="h-full w-full object-cover" />
        </div>
      </section>

      <section id="case-study" class="mx-auto max-w-7xl px-4 py-6 sm:px-6 lg:px-8">
        <div class="grid gap-6 rounded-3xl border border-slate-800 bg-slate-900/60 p-5 md:grid-cols-[1.15fr_1fr] md:p-7">
          <div class="grid gap-4">
            <div class="overflow-hidden rounded-2xl border border-slate-800">
              <img src="/case-study.jpg.jpg" alt="Residential case study with home battery deployment" class="h-full w-full object-cover" />
            </div>
            <div class="overflow-hidden rounded-2xl border border-slate-800">
              <img src="/case-study1.jpg.jpg" alt="Residential energy storage application detail" class="h-full w-full object-cover" />
            </div>
          </div>
          <div class="flex flex-col justify-center">
            <p class="text-xs font-semibold uppercase tracking-[0.2em] text-cyan-300">Application Case</p>
            <h3 class="mt-3 text-2xl font-semibold text-white">Real Home Deployment, Real Stability</h3>
            <p class="mt-4 text-sm leading-7 text-slate-300">
              Designed for self-use, backup power and EV charging. BETTENERGY systems reduce utility dependency and
              keep critical home loads online during grid outages with sub-10ms switching architecture.
            </p>
          </div>
        </div>
      </section>

      <section id="products" class="mx-auto max-w-7xl px-4 py-14 sm:px-6 lg:px-8">
        <div class="mb-7">
          <p class="text-xs font-semibold uppercase tracking-[0.2em] text-cyan-300">Core Product Matrix</p>
          <h3 class="mt-2 text-3xl font-semibold text-white">AIO / ELEBOX / ELESHELL</h3>
        </div>

        <div class="flex flex-wrap gap-2">
          <button
            v-for="tab in productTabs"
            :key="tab.key"
            type="button"
            class="rounded-full border px-5 py-2 text-sm font-semibold transition"
            :class="
              activeTab === tab.key
                ? 'border-cyan-400 bg-cyan-400/15 text-cyan-200'
                : 'border-slate-700 bg-slate-900/70 text-slate-300 hover:border-cyan-500/60 hover:text-cyan-200'
            "
            @click="activeTab = tab.key"
          >
            {{ tab.name }}
          </button>
        </div>

        <div
          v-for="tab in productTabs"
          v-show="activeTab === tab.key"
          :key="`panel-${tab.key}`"
          class="mt-6 grid gap-6 rounded-3xl border border-slate-800 bg-slate-900/60 p-5 md:grid-cols-2 md:p-7"
        >
          <div class="space-y-4">
            <div class="group relative overflow-hidden rounded-2xl border border-slate-800 bg-slate-950 shadow-lg shadow-cyan-900/20">
              <img :src="tab.image" :alt="`${tab.name} product primary photo`" class="h-full w-full object-cover transition duration-500 group-hover:scale-105" />
              <img
                v-if="tab.extraImages?.length"
                :src="tab.extraImages[0]"
                :alt="`${tab.name} product secondary photo`"
                class="absolute inset-0 h-full w-full object-cover opacity-0 transition duration-500 group-hover:opacity-100"
              />
            </div>

            <div v-if="tab.extraImages?.length" class="grid grid-cols-2 gap-3 lg:grid-cols-4">
              <div
                v-for="img in [tab.image, ...tab.extraImages]"
                :key="img"
                class="overflow-hidden rounded-xl border border-slate-800 bg-slate-950 shadow-lg shadow-slate-950/30"
              >
                <img :src="img" :alt="`${tab.name} detail angle`" class="h-24 w-full object-cover transition duration-300 hover:scale-105" />
              </div>
            </div>
          </div>
          <div class="flex flex-col justify-center">
            <h4 class="text-2xl font-semibold text-white">{{ tab.name }}</h4>
            <p class="mt-2 text-sm text-slate-300">{{ tab.subtitle }}</p>
            <ul class="mt-5 space-y-3">
              <li v-for="point in tab.points" :key="point" class="flex items-start gap-2 text-sm text-slate-200">
                <span class="mt-2 h-1.5 w-1.5 rounded-full bg-cyan-300"></span>
                <span>{{ point }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="manufacturing" class="mx-auto max-w-7xl px-4 pb-4 sm:px-6 lg:px-8">
        <div class="rounded-3xl border border-slate-800 bg-slate-900/60 p-6 md:p-8">
          <p class="text-xs font-semibold uppercase tracking-[0.2em] text-cyan-300">Manufacturing Excellence</p>
          <h3 class="mt-2 text-3xl font-semibold text-white">Source Factory Strength, Proven Quality Control</h3>
          <p class="mt-4 max-w-4xl text-sm leading-7 text-slate-300">
            BETTENERGY (Ninghua Times) integrates R&D, production, and system delivery under one industrial workflow.
            From battery thermal management to final assembly and testing, every batch is controlled with strict process
            standards to ensure consistent quality for global home energy projects.
          </p>

          <div class="mt-6 grid gap-4 md:grid-cols-3">
            <div
              v-for="img in manufacturingImages"
              :key="img"
              class="overflow-hidden rounded-xl border border-slate-800 bg-slate-950 shadow-lg shadow-cyan-950/25"
            >
              <img :src="img" alt="BETTENERGY manufacturing and quality showcase" class="h-56 w-full object-cover transition duration-500 hover:scale-105" />
            </div>
          </div>
        </div>
      </section>

      <section id="lifestyle" class="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8">
        <div class="rounded-3xl border border-slate-800 bg-slate-900/60 p-6 md:p-8">
          <p class="text-xs font-semibold uppercase tracking-[0.2em] text-cyan-300">Lifestyle & Scenarios</p>
          <h3 class="mt-2 text-3xl font-semibold text-white">Powering Homes Around the World</h3>
          <p class="mt-4 text-sm leading-7 text-slate-300">
            Real households choose BETTENERGY for lower bills, resilient backup power and cleaner living. The system
            blends advanced industrial engineering with modern family lifestyles.
          </p>

          <div class="mt-6 grid gap-4 md:grid-cols-3">
            <div
              v-for="img in lifestyleImages"
              :key="img"
              class="overflow-hidden rounded-xl border border-slate-800 bg-slate-950 shadow-lg shadow-slate-950/40"
            >
              <img :src="img" alt="Global home energy lifestyle scene" class="h-60 w-full object-cover transition duration-500 hover:scale-105" />
            </div>
          </div>
        </div>
      </section>

      <section id="inquiry" class="mx-auto max-w-7xl px-4 pb-14 sm:px-6 lg:px-8">
        <div class="grid gap-6 lg:grid-cols-2">
          <div class="rounded-3xl border border-slate-800 bg-slate-900/60 p-7">
            <p class="text-xs font-semibold uppercase tracking-[0.2em] text-cyan-300">Contact BETTENERGY</p>
            <h3 class="mt-2 text-3xl font-semibold text-white">Global Service, Fast Response</h3>
            <p class="mt-4 text-sm leading-7 text-slate-300">
              Manufacturing center in Fujian, China. We support global partners in US, Brazil, Germany and other
              markets with OEM/ODM capability and long-term technical support.
            </p>

            <div class="mt-6 space-y-3 text-sm text-slate-200">
              <p><span class="font-semibold text-cyan-200">Company:</span> Ninghua Times New Energy Technology Co., Ltd. (BETTENERGY)</p>
              <p><span class="font-semibold text-cyan-200">Website:</span> www.bettenergy.com</p>
              <p><span class="font-semibold text-cyan-200">Email:</span> taomingqi@bettenergy.com</p>
            </div>

            <div class="mt-6 rounded-2xl border border-slate-800 bg-slate-950/60 p-5">
              <p class="text-sm font-semibold text-white">Sales Contacts</p>
              <ul class="mt-3 space-y-2 text-sm text-slate-200">
                <li>Archie - taomingqi@bettenergy.com - WhatsApp: +86 19559809897</li>
                <li>Andy - andy@bettenergy.com - WhatsApp: +86 17859341119</li>
                <li>Jason - jason@bettenergy.com - WhatsApp: +86 18601610462</li>
                <li>Jane - jane@bettenergy.com - WhatsApp: +86 18759875301</li>
              </ul>
            </div>
          </div>

          <div class="rounded-3xl border border-slate-800 bg-slate-900/60 p-7">
            <h3 class="text-xl font-semibold text-white">Get a Free Quote</h3>
            <p class="mt-2 text-sm text-slate-300">Leave your project info and our team will reach out quickly.</p>

            <form ref="formRef" class="mt-6 space-y-4" @submit.prevent="handleSubmit">
              <input type="text" name="company" tabindex="-1" autocomplete="off" class="hidden" aria-hidden="true" />

              <div>
                <label for="name" class="mb-1 block text-sm font-medium text-slate-300">Name</label>
                <input
                  id="name"
                  name="name"
                  type="text"
                  required
                  class="w-full rounded-xl border border-slate-700 bg-slate-950 px-4 py-3 text-sm text-slate-100 outline-none transition focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20"
                  placeholder="Your full name"
                />
              </div>

              <div>
                <label for="email" class="mb-1 block text-sm font-medium text-slate-300">Email</label>
                <input
                  id="email"
                  name="email"
                  type="email"
                  required
                  class="w-full rounded-xl border border-slate-700 bg-slate-950 px-4 py-3 text-sm text-slate-100 outline-none transition focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20"
                  placeholder="name@email.com"
                />
              </div>

              <div>
                <label for="country" class="mb-1 block text-sm font-medium text-slate-300">Country</label>
                <select
                  id="country"
                  name="country"
                  required
                  class="w-full rounded-xl border border-slate-700 bg-slate-950 px-4 py-3 text-sm text-slate-100 outline-none transition focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20"
                >
                  <option v-for="country in countries" :key="country" :value="country">{{ country }}</option>
                </select>
              </div>

              <div>
                <label for="whatsapp" class="mb-1 block text-sm font-medium text-slate-300">WhatsApp Number</label>
                <input
                  id="whatsapp"
                  name="whatsapp"
                  type="tel"
                  required
                  class="w-full rounded-xl border border-slate-700 bg-slate-950 px-4 py-3 text-sm text-slate-100 outline-none transition focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20"
                  placeholder="+1 000 000 0000"
                />
              </div>

              <div>
                <label for="message" class="mb-1 block text-sm font-medium text-slate-300">Message</label>
                <textarea
                  id="message"
                  name="message"
                  rows="4"
                  required
                  class="w-full rounded-xl border border-slate-700 bg-slate-950 px-4 py-3 text-sm text-slate-100 outline-none transition focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20"
                  placeholder="Tell us your project needs..."
                ></textarea>
              </div>

              <button
                type="submit"
                :disabled="isSubmitting"
                class="w-full rounded-xl bg-cyan-400 px-6 py-3 text-sm font-semibold text-slate-950 transition hover:bg-cyan-300 disabled:cursor-not-allowed disabled:opacity-70"
              >
                {{ isSubmitting ? "Submitting..." : "Submit Inquiry" }}
              </button>

              <p
                v-if="submitStatus !== 'idle'"
                class="text-sm"
                :class="submitStatus === 'success' ? 'text-emerald-400' : 'text-rose-400'"
              >
                {{ submitMessage }}
              </p>
            </form>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>
