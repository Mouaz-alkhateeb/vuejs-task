/* stylelint-disable @stylistic/indentation */
<template>
  <div class="footer-container">
    <div class="footer-nav">
      <div
        class="active-bg"
        :style="indicatorStyle"
      />

      <div
        v-for="(tab, index) in tabs"
        :key="index"
        class="nav-item"
        :class="{ active: activeTab === index }"
        @click="activeTab = index"
      >
        <div class="icon-label-wrapper">
          <span class="icon-wrapper">
            <i
              class="icon"
              :class="tab.icon"
            />
            <i
              class="activeIcon"
              :class="tab.activeIcon"
            />
            <span
              v-if="tab.badge"
              class="badge"
              :class="tab.badgeClass"
            >{{ tab.badge }}</span>
          </span>
          <span class="label">{{ tab.label }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { nextTick, onMounted, ref, watch } from "vue"

const activeTab = ref(0)

const tabs = [ { icon: "bx bx-home", activeIcon: "bx bxs-home", label: "Home" }, { icon: "bx bx-store", activeIcon: "bx bxs-store", label: "Store", badge: "sale", badgeClass: "sale" }, { icon: "bx bx-heart", activeIcon: "bx bxs-heart", label: "Wishlist" }, { icon: "bx bx-cart", activeIcon: "bx bxs-cart", label: "Cart", badge: "0", badgeClass: "cart" }]

const navItems = ref([])
const indicatorStyle = ref({ left: "0px" })

const updateIndicator = () => {
  if (!navItems.value.length) return
  const el = navItems.value[activeTab.value]
  if (!el) return
  const parentRect = el.parentElement.getBoundingClientRect()
  const elRect = el.getBoundingClientRect()
  const left = elRect.left - parentRect.left + elRect.width / 2

  indicatorStyle.value = { left: `${left}px` }
}

onMounted(() => {
  nextTick(() => {
    navItems.value = document.querySelectorAll(".nav-item")
    updateIndicator()
    window.addEventListener("resize", updateIndicator)
  })
})

watch(activeTab, () => {
  updateIndicator()
})
</script>

<style scoped>
@import "https://unpkg.com/boxicons@2.1.1/css/boxicons.min.css";

.footer-container {
  display: flex;
  justify-content: center;
  padding: 1rem;
}

.footer-nav {
  position: relative;
  display: flex;
  overflow: visible;
  box-sizing: border-box;
  align-items: center;
  justify-content: space-between;
  border-radius: 40px;
  background: #fff;
  block-size: 70px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 15%);
  inline-size: calc(100% + 160px);
  margin-inline: -80px;
  max-inline-size: 580px;
  padding-inline: 80px;
}

.active-bg {
  position: absolute;
  z-index: 1;
  overflow: hidden;
  background: #6e278d;
  block-size: 60px;
  border-start-end-radius: 50% 100%;
  border-start-start-radius: 50% 100%;
  inline-size: 80px;
  inset-block-start: 10px;
  inset-inline-start: 50%;
  transform: translateX(-50%);
  transition: inset-inline-start 0.4s ease;
}

.active-bg::before {
  position: absolute;
  z-index: 2;
  background: #6e278d;
  block-size: 30px;
  border-start-end-radius: 100px 50px;
  border-start-start-radius: 100px 50px;
  content: "";
  inline-size: 180px;
  inset-block-end: 0;
  inset-inline-start: 50%;
  transform: translateX(-50%);
}

.nav-item {
  position: relative;
  z-index: 2;
  flex: 1;
  cursor: pointer;
  text-align: center;
}

.icon-label-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.icon-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  block-size: 32px;
  inline-size: 32px;
}

.icon,
.activeIcon {
  font-size: 26px;
  transition: 0.3s;
}

.icon {
  color: #333;
  opacity: 1;
}

.activeIcon {
  position: absolute;
  color: #fff;
  opacity: 0;
}

.nav-item.active .icon {
  opacity: 0;
}

.nav-item.active .activeIcon {
  opacity: 1;
}

.label {
  color: #333;
  font-size: 12px;
  font-weight: 500;
  margin-block-start: 6px;
  transition: 0.3s;
}

.nav-item.active .label {
  color: #fff;
}

.badge {
  position: absolute;
  border-radius: 10px;
  color: #fff;
  font-size: 10px;
  font-weight: 600;
  inset-block-start: -6px;
  inset-inline-end: -10px;
  padding-block: 2px;
  padding-inline: 6px;
}

.badge.sale {
  background: #ff6f91;
}

.badge.cart {
  background: #f4c430;
  color: #000;
}
</style>
