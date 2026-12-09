<template>
  <q-page class="page-light-premium q-pa-md">
           
    <div class="row items-center justify-between q-mb-md q-pa-md club-header-block text-white">
      <div class="row items-center q-gutter-x-md">
        <div class="bg-white flex flex-center shadow-2" style="width: 44px; height: 44px; border-radius: 12px;">
          <q-icon name="account_balance_wallet" size="26px" color="green-9" />
        </div>
        <div>
          <h5 class="q-my-none text-weight-bolder text-white font-fut" style="font-size: 1.4rem; letter-spacing: -0.5px;">{{ t('finances.headerTitle') }}</h5>
        </div>
      </div>
    </div>

    <q-tabs
      v-model="tab"
      dense
      class="text-grey-7 bg-white shadow-1 q-mb-md"
      active-color="green-9"
      indicator-color="green-9"
      align="justify"
      style="border-radius: 12px;"
    >
      <q-tab name="resumo" icon="receipt_long" :label="t('finances.tabs.resumo')" class="text-weight-bold" />
      <q-tab name="mensalidades" icon="calendar_month" :label="t('finances.tabs.mensalidades')" class="text-weight-bold" />
      <q-tab name="balanco" icon="balance" :label="t('finances.tabs.balanco')" class="text-weight-bold" />
    </q-tabs>

    <div v-if="loading" class="text-center q-pa-xl"><q-spinner-bars color="green-9" size="40px" /></div>

    <q-tab-panels v-else v-model="tab" animated class="bg-transparent">
               
      <!-- ABA 1: DÍVIDAS POR JOGO -->
      <q-tab-panel name="resumo" class="q-pa-none">
        <div class="text-subtitle2 text-weight-bold text-grey-8 q-mb-sm row items-center">
          <q-icon name="sports_soccer" class="q-mr-sm" size="sm" /> {{ t('finances.matches.pendingPayments') }}
        </div>

        <div v-if="groupedDebts.length === 0" class="text-center q-pa-xl match-card-light shadow-1">
          <q-icon name="task_alt" size="4em" class="text-green-5 q-mb-md" />
          <div class="text-h6 text-weight-bold text-dark">{{ t('finances.matches.allSettledTitle') }}</div>
          <p class="text-caption text-grey-6">{{ t('finances.matches.allSettledDesc') }}</p>
        </div>

        <q-list v-else class="q-gutter-y-sm">
          <q-expansion-item
            v-for="match in groupedDebts" 
            :key="match.id"
            class="match-card-light shadow-1 overflow-hidden"
            header-class="bg-white q-pa-md"
            expand-icon-class="text-grey-8"
          >
            <template v-slot:header>
              <q-item-section avatar>
                <q-avatar color="red-1" text-color="negative" icon="warning" />
              </q-item-section>
              <q-item-section>
                <q-item-label class="text-weight-bold text-dark">{{ match.location }}</q-item-label>
                <q-item-label caption class="text-grey-7">{{ formatDate(match.date) }}</q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-badge color="negative" class="text-weight-bold q-pa-sm">{{ t('finances.matches.missing', { count: match.unpaid_players.length }) }}</q-badge>
              </q-item-section>
            </template>
            <q-card>
              <q-card-section class="bg-grey-1 q-pa-none">
                <q-list separator>
                  <q-item v-for="player in match.unpaid_players" :key="player.id" class="q-py-md q-px-lg">
                    <q-item-section>
                      <q-item-label class="text-weight-bold text-dark row items-center">
                        {{ player.profiles?.name || player.virtual_players?.name || player.guest_name || t('stats.unknownPlayer') }}
                        <q-icon v-if="player.virtual_player_id" name="construction" color="amber-9" size="xs" class="q-ml-xs"><q-tooltip>Virtual</q-tooltip></q-icon>
                      </q-item-label>
                      <q-item-label caption>{{ t('finances.matches.value') }}<span class="text-negative text-weight-bold">{{ match.price_per_player }}€</span></q-item-label>
                    </q-item-section>
                    <q-item-section side>
                      <q-btn color="positive" icon="check" :label="t('finances.matches.btnPaid')" unelevated size="sm" class="text-weight-bold" style="border-radius: 6px;" @click="markPlayerPaid(match, player.id)" />
                    </q-item-section>
                  </q-item>
                </q-list>
              </q-card-section>
            </q-card>
          </q-expansion-item>
        </q-list>
      </q-tab-panel>

      <!-- ABA 2: MENSALIDADES -->
      <q-tab-panel name="mensalidades" class="q-pa-none">
                       
        <div class="row justify-between items-center q-mb-md">
          <div class="row items-center justify-between bg-white shadow-1 q-px-xs q-py-xs no-wrap" style="border-radius: 8px; border: 1px solid #e2e8f0; min-width: 220px; height: 36px;">
              <q-btn flat round dense icon="chevron_left" color="green-9" @click="changeMonth(-1)" />
              <div class="text-weight-bold text-dark text-center q-px-sm" style="font-size: 0.95rem; line-height: 1; flex-grow: 1;">
              {{ currentMonthLabel }}
              </div>
              <q-btn flat round dense icon="chevron_right" color="green-9" @click="changeMonth(1)" />
          </div>
                       
          <q-btn 
              color="green-9"
              icon="settings"
              :label="t('finances.monthly.btnStarters')"
              unelevated
              class="text-weight-bold shadow-1"
              style="border-radius: 8px; height: 36px; padding: 0 14px; font-size: 0.85rem;"
              @click="showConfigModal = true"
           />
        </div>

        <q-card flat class="match-card-light q-mb-md q-pa-md shadow-1">
          <div class="row items-center justify-between">
              <div class="text-caption text-weight-bold text-grey-8">{{ t('finances.monthly.gamesInMonth') }} <span class="text-dark">{{ gamesInMonth }}</span></div>
              <div class="row items-center">
              <span class="text-caption text-weight-bold text-grey-7 q-mr-sm">{{ t('finances.monthly.monthlyFee') }}</span>
              <span class="text-weight-bolder text-green-9 text-subtitle1">{{ currentMonthFee }}€</span>
              </div>
          </div>
        </q-card>

        <!-- CAIXA 1: FALTA PAGAR (Laranja) -->
        <div class="q-mb-md">
          <div class="row justify-between items-center q-mb-md">
            <div class="text-subtitle2 text-weight-bold text-orange-9 row items-center">
              <q-icon name="warning" size="sm" class="q-mr-sm" /> {{ t('finances.monthly.missingPayTitle') }} ({{ pendentes.length }})
            </div>
            <q-btn
              v-if="pendentes.length > 0 || groupedDebts.length > 0"
              unelevated
              color="green-9"
              text-color="white"
              icon="notifications_active"
              :label="t('finances.monthly.btnReminders')"
              class="text-weight-bold shadow-2 q-ml-sm"
              style="border-radius: 10px; padding: 6px 12px;"
              @click="sendPushReminder"
            />
          </div>

          <q-card flat class="bg-orange-1 shadow-1" style="border-radius: 12px; border: 1px solid #ffcc80;">
            <q-list separator>
              <q-item
                v-for="m in pendentes"
                :key="m.id"
                clickable
                @click="toggleMonthPayment(m.id)"
                class="q-py-md transition-hover"
              >
                <q-item-section>
                  <q-item-label class="text-weight-bold text-dark row items-center">
                    {{ m.name }}
                    <q-icon v-if="m.is_virtual" name="construction" color="amber-9" size="xs" class="q-ml-xs">
                      <q-tooltip>Virtual</q-tooltip>
                    </q-icon>
                  </q-item-label>
                </q-item-section>
                <q-item-section side>
                  <q-btn round dense unelevated icon="chevron_right" color="orange-4" text-color="dark" />
                </q-item-section>
              </q-item>

              <div v-if="pendentes.length === 0" class="q-pa-md text-center text-orange-8 text-weight-bold">
                {{ t('finances.monthly.allPaidUp') }}
              </div>
            </q-list>
          </q-card>
        </div>

        <!-- CAIXA 2: JÁ PAGOU (Verde) -->
        <div>
          <div class="text-subtitle2 text-weight-bold text-green-9 q-mb-sm row items-center">
            <q-icon name="check_circle" size="sm" class="q-mr-sm" /> {{ t('finances.monthly.alreadyPaidTitle') }} ({{ pagos.length }})
          </div>

          <q-card flat class="bg-green-1 shadow-1" style="border-radius: 12px; border: 1px solid #a5d6a7;">
            <q-list separator>
              <q-item
                v-for="m in pagos"
                :key="m.id"
                clickable
                @click="toggleMonthPayment(m.id)"
                class="q-py-md transition-hover"
              >
                <q-item-section>
                  <q-item-label class="text-weight-bold text-dark row items-center">
                    {{ m.name }}
                    <q-icon v-if="m.is_virtual" name="construction" color="amber-9" size="xs" class="q-ml-xs">
                      <q-tooltip>Virtual</q-tooltip>
                    </q-icon>
                  </q-item-label>
                </q-item-section>
                <q-item-section side>
                  <q-icon name="undo" color="green-7" size="sm" />
                </q-item-section>
              </q-item>

              <div v-if="pagos.length === 0" class="q-pa-md text-center text-green-8 text-weight-bold">
                {{ t('finances.monthly.noPaymentsThisMonth') }}
              </div>
            </q-list>
          </q-card>
        </div>

      </q-tab-panel>

      <!-- ABA 3: BALANÇO E REGISTOS -->
      <q-tab-panel name="balanco" class="q-pa-none">
        <!-- DROPDOWN DE FILTRO DE REGISTOS (PADRÃO: DESDE SEMPRE + MESES COM REGISTOS) -->
        <div class="row items-center justify-between q-mb-md q-gutter-sm">
          <q-select
            v-model="selectedBalanceMonth"
            :options="balanceMonthOptions"
            emit-value
            map-options
            outlined
            dense
            color="green-9"
            bg-color="white"
            class="col"
            style="border-radius: 10px;"
          />

          <q-btn
            unelevated
            dense
            color="green-9"
            icon="add"
            :label="t('finances.balance.btnExtraRecord')"
            class="q-px-sm text-weight-bold"
            style="border-radius: 10px; height: 40px;"
            @click="openExtraDialog"
          />
        </div>

        <!-- RODA GLOBAL (GANHOS VS GASTOS DESDE SEMPRE) -->
        <q-card flat class="match-card-light q-pa-md q-mb-md shadow-1">
          <div class="row items-center justify-between q-mb-sm">
            <div class="text-caption text-weight-bold text-grey-7 text-uppercase">
              {{ t('finances.balance.globalBalance') }}
            </div>
            <div class="text-caption text-weight-bold text-green-9">
              {{ t('finances.balance.allTime') }}
            </div>
          </div>

          <div class="column items-center justify-center q-my-sm">
            <div style="position: relative; width: 210px; height: 210px;">
              <svg viewBox="0 0 200 200" style="width: 100%; height: 100%; transform: rotate(-90deg);">
                <circle cx="100" cy="100" r="76" fill="none" stroke="#e0e0e0" stroke-width="20" />
                <circle
                  v-if="donutStats.total > 0"
                  cx="100"
                  cy="100"
                  r="76"
                  fill="none"
                  stroke="#c10015"
                  stroke-width="20"
                />
                <circle
                  v-if="donutStats.income > 0"
                  cx="100"
                  cy="100"
                  r="76"
                  fill="none"
                  stroke="#1b5e20"
                  stroke-width="20"
                  stroke-linecap="round"
                  :stroke-dasharray="`${donutStats.incomeDash} ${donutStats.circumference}`"
                />
              </svg>

              <div
                class="column items-center justify-center text-center"
                style="position: absolute; inset: 0; pointer-events: none;"
              >
                <div class="text-caption text-grey-6 text-weight-bold" style="font-size: 10px;">
                  {{ t('finances.balance.netBalanceLabel') }}
                </div>
                <div
                  class="text-subtitle1 text-weight-bolder"
                  :class="donutStats.net >= 0 ? 'text-green-9' : 'text-negative'"
                >
                  {{ donutStats.net >= 0 ? '+' : '' }}{{ donutStats.net.toFixed(2) }}€
                </div>
                <div class="row items-center q-gutter-x-xs q-mt-xs" style="font-size: 11px;">
                  <span class="text-green-9 text-weight-bold">+{{ donutStats.income.toFixed(0) }}€</span>
                  <span class="text-grey-5">|</span>
                  <span class="text-negative text-weight-bold">-{{ donutStats.expense.toFixed(0) }}€</span>
                </div>
              </div>
            </div>

            <div class="row items-center justify-center q-gutter-x-md q-mt-xs">
              <div class="row items-center">
                <span style="width: 10px; height: 10px; border-radius: 50%; background: #1b5e20; display: inline-block;" class="q-mr-xs"></span>
                <span class="text-caption text-weight-bold text-dark">{{ t('finances.balance.incomeLabel') }}: {{ donutStats.income.toFixed(2) }}€</span>
              </div>
              <div class="row items-center">
                <span style="width: 10px; height: 10px; border-radius: 50%; background: #c10015; display: inline-block;" class="q-mr-xs"></span>
                <span class="text-caption text-weight-bold text-dark">{{ t('finances.balance.expenseLabel') }}: {{ donutStats.expense.toFixed(2) }}€</span>
              </div>
            </div>
          </div>
        </q-card>

        <!-- LISTA DE REGISTOS FILTRADOS -->
        <div class="q-mb-md">
          <div class="text-caption text-weight-bold text-grey-7 text-uppercase q-mb-xs">
            {{ t('finances.balance.logsTitle') }} • {{ selectedBalanceLabel }} ({{ filteredPaymentLogs.length }})
          </div>

          <div v-if="filteredPaymentLogs.length === 0" class="match-card-light q-pa-md text-center text-caption text-grey-6">
            {{ t('finances.balance.noLogs') }}
          </div>

          <q-list v-else class="q-gutter-y-xs">
            <q-card
              v-for="log in filteredPaymentLogs"
              :key="log.key"
              flat
              class="match-card-light q-pa-sm shadow-1"
            >
              <div class="row items-center justify-between no-wrap">
                <div class="row items-center no-wrap col" style="min-width: 0;">
                  <q-icon
                    :name="log.icon || (log.type === 'monthly' ? 'calendar_month' : 'sports_soccer')"
                    :color="log.isExpense ? 'negative' : 'green-9'"
                    size="sm"
                    class="q-mr-sm"
                  />
                  <div style="min-width: 0;">
                    <div class="text-weight-bold text-dark text-ellipsis row items-center no-wrap">
                      <span class="text-ellipsis">{{ log.playerName }}</span>
                      <q-icon v-if="log.isVirtual" name="construction" color="amber-9" size="xs" class="q-ml-xs" style="flex-shrink: 0;">
                        <q-tooltip>Virtual</q-tooltip>
                      </q-icon>
                    </div>
                    <div class="text-caption text-grey-7 text-ellipsis">{{ log.description }}</div>
                  </div>
                </div>

                <div class="row items-center q-ml-sm" style="flex-shrink: 0;">
                  <div class="column items-end">
                    <span
                      class="text-weight-bolder"
                      :class="log.isExpense ? 'text-negative' : 'text-green-9'"
                    >
                      {{ log.isExpense ? '-' : '+' }}{{ log.amount.toFixed(2) }}€
                    </span>
                    <span class="text-caption text-grey-6" style="font-size: 11px;">{{ log.dateLabel }}</span>
                  </div>
                  <q-btn
                    v-if="log.isExtra"
                    flat
                    round
                    dense
                    size="xs"
                    icon="close"
                    color="grey-6"
                    class="q-ml-xs"
                    @click="deleteExtraRecord(log)"
                  />
                </div>
              </div>
            </q-card>
          </q-list>
        </div>
      </q-tab-panel>
    </q-tab-panels>

    <!-- MODAL: CONFIGURAR TITULARES -->
    <q-dialog v-model="showConfigModal">
      <q-card style="min-width: 320px; border-radius: 16px;">
        <q-card-section class="bg-dark text-white row items-center q-py-md">
          <div class="text-weight-bold">{{ t('finances.configModal.title') }}</div>
          <q-space /><q-btn icon="close" flat round dense color="grey-4" v-close-popup />
        </q-card-section>
                   
        <q-card-section class="q-pa-none bg-grey-1" style="max-height: 60vh; overflow-y: auto;">
          <q-list separator>
            <!-- Mudamos de "t" para "titular" -->
            <q-item v-for="titular in titularesModal" :key="titular.id" class="q-py-md bg-white">
              <q-item-section>
                <q-item-label class="text-weight-bold row items-center">
                  {{ titular.name }}
                  <q-icon v-if="titular.is_virtual" name="construction" color="amber-9" size="xs" class="q-ml-xs">
                    <q-tooltip>Virtual</q-tooltip>
                  </q-icon>
                </q-item-label>
              </q-item-section>
              
              <q-item-section side>
                  <q-select
                  :model-value="titular.billing_mode"
                  :options="[{label: t('finances.configModal.optMonthly'), value:'monthly'}, {label: t('finances.configModal.optPerMatch'), value:'per_match'}]"
                  emit-value map-options dense outlined color="green-9" style="width: 120px; font-size: 11px;"
                  @update:model-value="(val) => updateBillingMode(titular, val)"
                  />
              </q-item-section>
            </q-item>
            
            <div v-if="titularesAtivos.length === 0" class="q-pa-md text-center text-grey-6">
              {{ t('finances.configModal.noStartersDef') }}
            </div>
          </q-list>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- MODAL ADICIONAR REGISTO EXTRA -->
    <q-dialog v-model="extraDialog">
      <q-card style="width: 100%; max-width: 380px; border-radius: 16px;">
        <q-card-section class="row items-center justify-between q-pb-none">
          <div class="text-subtitle1 text-weight-bold text-dark">{{ t('finances.balance.modalExtraTitle') }}</div>
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section class="q-gutter-y-md">
          <q-btn-toggle
            v-model="extraForm.kind"
            spread
            no-caps
            unelevated
            rounded
            toggle-color="green-9"
            color="grey-2"
            text-color="dark"
            :options="[
              { label: t('finances.balance.optIncome'), value: 'income' },
              { label: t('finances.balance.optExpense'), value: 'expense' }
            ]"
          />

          <q-input
            v-model="extraForm.title"
            outlined
            dense
            :label="t('finances.balance.inputDescLabel')"
          />

          <q-input
            v-model.number="extraForm.amount"
            type="number"
            step="0.5"
            min="0.01"
            outlined
            dense
            suffix="€"
            :label="t('finances.balance.inputAmountLabel')"
          />
        </q-card-section>

        <q-card-actions align="right" class="q-px-md q-pb-md">
          <q-btn flat :label="t('finances.balance.btnCancel')" color="grey-7" v-close-popup />
          <q-btn
            unelevated
            :label="t('finances.balance.btnSave')"
            :color="extraForm.kind === 'expense' ? 'negative' : 'green-9'"
            :loading="savingExtra"
            @click="saveExtraRecord"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

  </q-page>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { supabase } from 'boot/supabase'
import { useAuthStore } from 'stores/useAuthStore'
import { useClubStore } from 'stores/useClubStore'
import { useQuasar } from 'quasar'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'

const router = useRouter()
const props = defineProps(['id'])
const authStore = useAuthStore()
const clubStore = useClubStore()
const $q = useQuasar()
const { t, locale } = useI18n()

const loading = ref(true)
const tab = ref('resumo')

const today = new Date()
const selectedMonthStr = ref(`${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}`)

const currentMonthLabel = computed(() => {
  if (!selectedMonthStr.value) return ''
  const [year, month] = selectedMonthStr.value.split('-')
  const d = new Date(year, month - 1)
  
  // Uses navigator.language for dynamic locale, falling back to pt-PT
  const label = d.toLocaleString(locale.value, { month: 'long', year: 'numeric' })
  return label.charAt(0).toUpperCase() + label.slice(1)
})

function changeMonth(offset) {
  let [year, month] = selectedMonthStr.value.split('-').map(Number)
  month += offset
  if (month < 1) { month = 12; year -= 1 } 
  else if (month > 12) { month = 1; year += 1 }
  selectedMonthStr.value = `${year}-${String(month).padStart(2, '0')}`
  fetchFinances()
}

const membersList = ref([])
const paymentsList = ref([])
const groupedDebts = ref([])

const monthlyPricePerGame = ref(4)
const gamesInMonth = ref(0)
const currentMonthFee = ref(0)
const showConfigModal = ref(false)

const allTitularIds = ref([])
const titularIds = ref([])

// Nunca perde jogadores em 'per_match' -> usar no modal de titulares
const titularesModal = computed(() => {
  const [yearStr, monthStr] = selectedMonthStr.value.split('-')
  const year = Number(yearStr)
  const month = Number(monthStr)

  return membersList.value
    .filter(m => allTitularIds.value.includes(m.id))
    .map(m => {
      const payment = paymentsList.value.find(p =>
        p.year === year &&
        p.month === month &&
        (m.is_virtual ? p.virtual_player_id === m.id : p.profile_id === m.id)
      )

      return {
        ...m,
        billing_mode: payment?.billing_mode || 'monthly',
        paid: Boolean(payment?.paid)
      }
    })
})

const titularesAtivos = computed(() => {
  const [yearStr, monthStr] = selectedMonthStr.value.split('-')
  const year = Number(yearStr)
  const month = Number(monthStr)

  return membersList.value
    .filter(m => titularIds.value.includes(m.id))
    .map(m => {
      const payment = paymentsList.value.find(p =>
        p.year === year &&
        p.month === month &&
        (m.is_virtual ? p.virtual_player_id === m.id : p.profile_id === m.id)
      )

      return {
        ...m,
        billing_mode: payment?.billing_mode || 'monthly',
        paid: Boolean(payment?.paid)
      }
    })
})

const mensalistas = computed(() =>
  titularesAtivos.value.filter(m => m.billing_mode === 'monthly')
)

const pendentes = computed(() => mensalistas.value.filter(m => !isMonthPaid(m)))
const pagos = computed(() => mensalistas.value.filter(m => isMonthPaid(m)))

function isMonthPaid(member) {
  const [yearStr, monthStr] = selectedMonthStr.value.split('-')
  const year = Number(yearStr)
  const month = Number(monthStr)

  const p = paymentsList.value.find(pay =>
    pay.year === year &&
    pay.month === month &&
    (member.is_virtual ? pay.virtual_player_id === member.id : pay.profile_id === member.id)
  )
  return Boolean(p?.paid)
}

function formatDate(isoStr) {
  return new Date(isoStr).toLocaleDateString(locale.value, { weekday: 'short', day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' })
}

const matchBalances = ref([])

const paymentLogs = ref([])

function addPaymentLog(entry) {
  paymentLogs.value = [
    entry,
    ...paymentLogs.value.filter(item => item.key !== entry.key)
  ]
}

function removePaymentLog(key) {
  paymentLogs.value = paymentLogs.value.filter(item => item.key !== key)
}

const extraDialog = ref(false)
const savingExtra = ref(false)
const extraForm = ref({
  kind: 'expense',
  title: '',
  amount: null
})

function openExtraDialog() {
  extraForm.value = { kind: 'expense', title: '', amount: null }
  extraDialog.value = true
}

async function saveExtraRecord() {
  const title = extraForm.value.title?.trim()
  const amount = Number(extraForm.value.amount)
  if (!title || !amount || amount <= 0) {
    $q.notify({ type: 'warning', message: t('finances.notify.warnFillExtra') })
    return
  }

  savingExtra.value = true
  const isExpense = extraForm.value.kind === 'expense'

  const { data, error } = await supabase
    .from('club_extra_transactions')
    .insert({
      club_id: props.id,
      kind: extraForm.value.kind,
      title,
      amount
    })
    .select()
    .single()

  savingExtra.value = false

  if (error) {
    console.error('Erro ao guardar registo extra:', error)
    $q.notify({ type: 'negative', message: t('finances.notify.errSaveExtra') + error.message })
    return
  }

  if (data) {
    const dt = new Date(data.created_at)
    addPaymentLog({
      key: `extra_${data.id}`,
      extraId: data.id,
      isExtra: true,
      isExpense,
      icon: isExpense ? 'trending_down' : 'trending_up',
      type: 'extra',
      year: dt.getFullYear(),
      month: dt.getMonth() + 1,
      playerName: data.title,
      description: isExpense ? t('finances.balance.extraExpenseDesc') : t('finances.balance.extraIncomeDesc'),
      amount: Number(data.amount),
      dateLabel: t('finances.balance.now'),
      timestamp: dt.getTime()
    })
    extraDialog.value = false
    $q.notify({ type: 'positive', message: t('finances.notify.extraSaved') })
  }
}

async function markPlayerPaid(match, presenceId) {
  const playerObj = match.unpaid_players.find(p => p.id === presenceId)
  const nowIso = new Date().toISOString()
  const nowTs = new Date(nowIso).getTime()
  const matchDateObj = new Date(match.date)

  const { error } = await supabase
    .from('match_presences')
    .update({ paid: true, paid_at: nowIso })
    .eq('id', presenceId)

  if (!error) {
    const logKey = `match_${presenceId}`
    paidTimestamps.value[logKey] = nowTs

    if (playerObj) {
      const playerName =
        playerObj.profiles?.name ||
        playerObj.virtual_players?.name ||
        playerObj.guest_name ||
        t('stats.unknownPlayer')

      addPaymentLog({
        key: logKey,
        type: 'match',
        year: matchDateObj.getFullYear(),
        month: matchDateObj.getMonth() + 1,
        isExpense: false,
        isExtra: false,
        isVirtual: Boolean(playerObj.virtual_player_id),
        icon: 'sports_soccer',
        playerName,
        description: t('finances.balance.matchLogDesc', { location: match.location, date: formatDate(match.date) }),
        amount: Number(match.price_per_player) || 0,
        dateLabel: formatPaidTime(nowTs),
        timestamp: nowTs
      })
    }

    match.unpaid_players = match.unpaid_players.filter(p => p.id !== presenceId)
    $q.notify({ type: 'positive', message: t('finances.notify.paymentRegistered') })

    if (match.unpaid_players.length === 0) {
      await supabase.from('matches').update({ paid: true }).eq('id', match.id)
      groupedDebts.value = groupedDebts.value.filter(m => m.id !== match.id)
      $q.notify({ type: 'positive', icon: 'celebration', message: t('finances.notify.matchLiquidated') })
    }
  }
}

async function toggleMonthPayment(memberId) {
  const member = titularesAtivos.value.find(m => m.id === memberId)
  if (!member) return

  const [yearStr, monthStr] = selectedMonthStr.value.split('-')
  const year = Number(yearStr)
  const month = Number(monthStr)
  const existingPayment = paymentsList.value.find(p =>
    member.is_virtual ? p.virtual_player_id === member.id : p.profile_id === member.id
  )

  const nowIso = new Date().toISOString()
  const nowTs = new Date(nowIso).getTime()
  let newPaidStatus = true

  // 1. Atualizar ou inserir o pagamento mensal com paid_at
  if (existingPayment) {
    newPaidStatus = !existingPayment.paid
    const nextPaidAt = newPaidStatus ? nowIso : null

    const { error } = await supabase
      .from('club_monthly_payments')
      .update({ paid: newPaidStatus, paid_at: nextPaidAt })
      .eq('id', existingPayment.id)

    if (!error) {
      existingPayment.paid = newPaidStatus
      existingPayment.paid_at = nextPaidAt
    }
  } else {
    const payload = {
      club_id: props.id,
      year,
      month,
      paid: true,
      paid_at: nowIso,
      billing_mode: 'monthly'
    }
    if (member.is_virtual) payload.virtual_player_id = member.id
    else payload.profile_id = member.id

    const { data, error } = await supabase
      .from('club_monthly_payments')
      .insert([payload])
      .select()
      .single()

    if (!error && data) {
      paymentsList.value.push(data)
      newPaidStatus = true
    }
  }

  // 2. Sincronizar presenças nos jogos deste mês e remover logs individuais de jogo
  const startDate = `${yearStr}-${monthStr}-01T00:00:00.000Z`
  const lastDay = new Date(year, month, 0).getDate()
  const endDate = `${yearStr}-${monthStr}-${String(lastDay).padStart(2, '0')}T23:59:59.999Z`

  const { data: monthMatches } = await supabase
    .from('matches')
    .select('id')
    .eq('club_id', props.id)
    .gte('date', startDate)
    .lte('date', endDate)

  if (monthMatches && monthMatches.length > 0) {
    const matchIds = monthMatches.map(m => m.id)
    const column = member.is_virtual ? 'virtual_player_id' : 'profile_id'

    const { data: playerPresences } = await supabase
      .from('match_presences')
      .select('id')
      .in('match_id', matchIds)
      .eq(column, member.id)

    if (playerPresences) {
      for (const pr of playerPresences) {
        removePaymentLog(`match_${pr.id}`)
      }
    }

    await supabase
      .from('match_presences')
      .update({
        paid: newPaidStatus,
        paid_at: newPaidStatus ? nowIso : null
      })
      .in('match_id', matchIds)
      .eq(column, member.id)

    if (!newPaidStatus) {
      await supabase
        .from('matches')
        .update({ paid: false })
        .in('id', matchIds)
    }
  }

  // 3. Registar ou remover o pagamento único da mensalidade no Balanço
  const monthlyKey = `monthly_${member.id}_${year}_${month}`
  if (newPaidStatus) {
    paidTimestamps.value[monthlyKey] = nowTs
    addPaymentLog({
      key: monthlyKey,
      type: 'monthly',
      year,
      month,
      isExpense: false,
      isExtra: false,
      isVirtual: Boolean(member.is_virtual),
      icon: 'calendar_month',
      playerName: member.name,
      description: t('finances.balance.monthlyLogDesc', {
        month: String(month).padStart(2, '0'),
        year,
        games: gamesInMonth.value
      }),
      amount: Number(currentMonthFee.value) || 0,
      dateLabel: formatPaidTime(nowTs),
      timestamp: nowTs
    })
  } else {
    delete paidTimestamps.value[monthlyKey]
    removePaymentLog(monthlyKey)
  }

  await fetchFinances()
}

async function deleteExtraRecord(log) {
  if (!log.extraId) return
  const { error } = await supabase
    .from('club_extra_transactions')
    .delete()
    .eq('id', log.extraId)

  if (!error) {
    removePaymentLog(log.key)
  }
}

// Por defeito: null = "Desde sempre" (saldo global). Se escolher um mês, fica 'YYYY-MM'.
const selectedBalanceMonth = ref(null)

const balanceMonthOptions = computed(() => {
  const monthsWithLogs = new Set()

  for (const log of paymentLogs.value) {
    if (log.year && log.month) {
      monthsWithLogs.add(`${log.year}-${String(log.month).padStart(2, '0')}`)
    }
  }

  const monthItems = Array.from(monthsWithLogs)
    .sort((a, b) => b.localeCompare(a))
    .map(ym => {
      const [y, m] = ym.split('-')
      const d = new Date(Number(y), Number(m) - 1)
      const txt = d.toLocaleString(locale.value, { month: 'long', year: 'numeric' })
      return {
        label: txt.charAt(0).toUpperCase() + txt.slice(1),
        value: ym
      }
    })

  return [
    { label: t('finances.balance.allTime'), value: null },
    ...monthItems
  ]
})

const selectedBalanceLabel = computed(() => {
  const found = balanceMonthOptions.value.find(o => o.value === selectedBalanceMonth.value)
  return found ? found.label : t('finances.balance.allTime')
})

const filteredPaymentLogs = computed(() => {
  if (!selectedBalanceMonth.value) return paymentLogs.value
  const [targetYear, targetMonth] = selectedBalanceMonth.value.split('-').map(Number)
  return paymentLogs.value.filter(log => log.year === targetYear && log.month === targetMonth)
})

// Saldo sempre GLOBAL (todos os registos desde sempre)
const donutStats = computed(() => {
  let income = 0
  let expense = 0

  for (const log of paymentLogs.value) {
    if (log.isExpense) {
      expense += Number(log.amount) || 0
    } else {
      income += Number(log.amount) || 0
    }
  }

  const total = income + expense
  const radius = 76
  const circumference = 2 * Math.PI * radius
  const incomeDash = total > 0 ? (income / total) * circumference : 0

  return {
    income,
    expense,
    total,
    net: income - expense,
    circumference,
    incomeDash
  }
})

async function fetchFinances() {
  loading.value = true

  try {
    const [yearStr, monthStr] = selectedMonthStr.value.split('-')
    const year = Number(yearStr)
    const month = Number(monthStr)

    // 1. Buscar definições do clube (preço por jogo dos mensalistas e titulares fixos em default_squad)
    const { data: clubData, error: clubError } = await supabase
      .from('clubs')
      .select('*')
      .eq('id', props.id)
      .single()

    if (clubError) throw clubError

    if (clubData) {
      const configuredPrice =
        clubData.monthly_price_per_game ??
        clubData.monthly_game_price ??
        clubData.price_per_game_monthly ??
        clubData.price_monthly_game ??
        clubData.default_price_per_player

      if (configuredPrice !== undefined && configuredPrice !== null) {
        monthlyPricePerGame.value = Number(configuredPrice)
      }
    }

    // 2. Buscar membros do clube e jogadores virtuais
    const [{ data: clubMembersData, error: membersError }, { data: virtualPlayersData, error: virtualError }] =
      await Promise.all([
        supabase
          .from('club_members')
          .select('profile_id, profiles(id, name)')
          .eq('club_id', props.id),
        supabase
          .from('virtual_players')
          .select('id, name')
          .eq('club_id', props.id)
      ])

    if (membersError) throw membersError
    if (virtualError) throw virtualError

    const allMembers = []

    if (clubMembersData) {
      for (const cm of clubMembersData) {
        if (!cm.profile_id) continue
        allMembers.push({
          id: cm.profile_id,
          name: cm.profiles?.name || t('stats.unknownPlayer'),
          is_virtual: false
        })
      }
    }

    if (virtualPlayersData) {
      for (const vp of virtualPlayersData) {
        allMembers.push({
          id: vp.id,
          name: vp.name,
          is_virtual: true
        })
      }
    }

    membersList.value = allMembers

    // 3. Buscar todos os pagamentos mensais do clube
    const { data: allMonthlyPaymentsData, error: monthlyError } = await supabase
      .from('club_monthly_payments')
      .select('*')
      .eq('club_id', props.id)

    if (monthlyError) throw monthlyError

    paymentsList.value = (allMonthlyPaymentsData || []).filter(
      mp => mp.year === year && mp.month === month
    )

    // 4. Buscar jogos do clube com presenças
    const { data: matchesData, error: matchesError } = await supabase
      .from('matches')
      .select(`
        id,
        date,
        location,
        status,
        paid,
        price_per_player,
        match_presences (
          id,
          profile_id,
          virtual_player_id,
          guest_name,
          status,
          paid,
          paid_at,
          created_at,
          profiles (
            id,
            name
          ),
          virtual_players (
            id,
            name
          )
        )
      `)
      .eq('club_id', props.id)
      .order('date', { ascending: false })

    if (matchesError) throw matchesError

    // 5. Buscar registos financeiros extras
    const { data: extraTxData, error: extraError } = await supabase
      .from('club_extra_transactions')
      .select('id, kind, title, amount, created_at')
      .eq('club_id', props.id)
      .order('created_at', { ascending: false })

    if (extraError) throw extraError

    // 6. Filtrar jogos do mês selecionado, calcular mensalidade e definir titulares a partir de default_squad
    const matchesInSelectedMonth = (matchesData || []).filter(m => {
      const d = new Date(m.date)
      return d.getFullYear() === year && d.getMonth() + 1 === month
    })

    gamesInMonth.value = matchesInSelectedMonth.length
    currentMonthFee.value = Number((matchesInSelectedMonth.length * monthlyPricePerGame.value).toFixed(2))

    const currentMonthModeByMember = new Map()
    for (const mp of paymentsList.value) {
      const memberId = mp.profile_id || mp.virtual_player_id
      if (memberId && mp.billing_mode) {
        currentMonthModeByMember.set(memberId, mp.billing_mode)
      }
    }

    const defaultSquad = Array.isArray(clubData?.default_squad) ? clubData.default_squad : []
    const squadIds = defaultSquad
      .map(item => (typeof item === 'object' ? item.value : item))
      .filter(Boolean)

    // Todos os titulares do clube (para o modal nunca perder ninguém)
    allTitularIds.value = squadIds

    // Apenas quem está em mensalidade no mês selecionado (quem está em 'per_match' sai das mensalidades deste mês)
    titularIds.value = squadIds.filter(
      id => currentMonthModeByMember.get(id) !== 'per_match'
    )

    // Conjunto de (jogador + ano + mês) com mensalidade efetivamente paga para não duplicar no log de jogos
    const monthlyCoveredSet = new Set()
    for (const mp of (allMonthlyPaymentsData || [])) {
      const memberId = mp.profile_id || mp.virtual_player_id
      if (memberId && mp.paid === true) {
        monthlyCoveredSet.add(`${memberId}_${mp.year}_${mp.month}`)
      }
    }

    // 7. Contar jogos por ano/mês para calcular o valor total de cada mensalidade
    const gamesCountByYearMonth = new Map()
    for (const m of (matchesData || [])) {
      const d = new Date(m.date)
      const ymKey = `${d.getFullYear()}_${d.getMonth() + 1}`
      gamesCountByYearMonth.set(ymKey, (gamesCountByYearMonth.get(ymKey) || 0) + 1)
    }

    // 8. Calcular dívidas, balanço por jogo e registos pagos por jogo
    const debts = []
    const balances = []
    const initialLogs = []
    const now = new Date()

    if (matchesData) {
      for (const m of matchesData) {
        const confirmedPlayers = (m.match_presences || []).filter(p => p.status === 'confirmed')
        const unitPrice = Number(m.price_per_player) || 0
        const matchDateObj = new Date(m.date)
        const matchYear = matchDateObj.getFullYear()
        const matchMonth = matchDateObj.getMonth() + 1

        const historicalPayments = (allMonthlyPaymentsData || []).filter(
          hp => hp.year === matchYear && hp.month === matchMonth
        )

        const unpaidPlayers = []
        let paidPlayersCount = 0
        let pendingPlayersCount = 0

        for (const p of confirmedPlayers) {
          const memberId = p.profile_id || p.virtual_player_id
          const histPay = historicalPayments.find(hp =>
            p.virtual_player_id ? hp.virtual_player_id === memberId : hp.profile_id === memberId
          )

          const isTitularInClub = Boolean(memberId && allTitularIds.value.includes(memberId))
          const modeInMatchMonth = histPay?.billing_mode || (isTitularInClub ? 'monthly' : 'per_match')
          const isMonthlyMemberInMatchMonth = isTitularInClub && modeInMatchMonth === 'monthly'

          const isMonthlyCovered = histPay?.paid === true || isMonthlyMemberInMatchMonth

          if (p.paid === true || isMonthlyCovered) {
            paidPlayersCount++
          } else if (matchDateObj <= now || m.status === 'fechado') {
            pendingPlayersCount++
            unpaidPlayers.push(p)
          }

          const isMonthlyInThatMonth =
            memberId && monthlyCoveredSet.has(`${memberId}_${matchYear}_${matchMonth}`)

          if (p.paid === true && !isMonthlyInThatMonth) {
            const key = `match_${p.id}`
            const fallbackTs = new Date(m.date || p.created_at).getTime()
            const ts = p.paid_at
              ? new Date(p.paid_at).getTime()
              : (paidTimestamps.value[key] || fallbackTs)

            const playerName =
              p.profiles?.name ||
              p.virtual_players?.name ||
              p.guest_name ||
              t('stats.unknownPlayer')

            initialLogs.push({
              key,
              type: 'match',
              year: matchYear,
              month: matchMonth,
              isExpense: false,
              isExtra: false,
              isVirtual: Boolean(p.virtual_player_id),
              icon: 'sports_soccer',
              playerName,
              description: t('finances.balance.matchLogDesc', { location: m.location, date: formatDate(m.date) }),
              amount: unitPrice,
              dateLabel: formatPaidTime(ts),
              timestamp: ts
            })
          }
        }

        if (unpaidPlayers.length > 0) {
          if (m.paid) {
            await supabase.from('matches').update({ paid: false }).eq('id', m.id)
            m.paid = false
          }
          debts.push({
            ...m,
            unpaid_players: unpaidPlayers
          })
        }

        if (confirmedPlayers.length > 0) {
          const collectedAmount = paidPlayersCount * unitPrice
          const pendingAmount = pendingPlayersCount * unitPrice

          balances.push({
            id: m.id,
            date: m.date,
            location: m.location,
            price_per_player: unitPrice,
            collectedAmount,
            pendingAmount,
            isBalanced: pendingAmount === 0
          })
        }
      }
    }

    groupedDebts.value = debts
    matchBalances.value = balances

    // 9. Registos únicos de mensalidades pagas com o total do respetivo mês
    for (const mp of (allMonthlyPaymentsData || [])) {
      if (mp.paid === true) {
        const memberId = mp.profile_id || mp.virtual_player_id
        const member = membersList.value.find(m => m.id === memberId)
        const key = `monthly_${memberId}_${mp.year}_${mp.month}`
        const fallbackTs = new Date(
          mp.created_at || `${mp.year}-${String(mp.month).padStart(2, '0')}-01T12:00:00Z`
        ).getTime()
        const ts = mp.paid_at
          ? new Date(mp.paid_at).getTime()
          : (paidTimestamps.value[key] || fallbackTs)

        const gamesInThatMonth = gamesCountByYearMonth.get(`${mp.year}_${mp.month}`) || 0
        const totalPaidForMonth = Number((gamesInThatMonth * monthlyPricePerGame.value).toFixed(2))

        initialLogs.push({
          key,
          type: 'monthly',
          year: mp.year,
          month: mp.month,
          isExpense: false,
          isExtra: false,
          isVirtual: Boolean(mp.virtual_player_id || member?.is_virtual),
          icon: 'calendar_month',
          playerName: member?.name || t('finances.balance.monthlyPlayerFallback'),
          description: t('finances.balance.monthlyLogDesc', {
            month: String(mp.month).padStart(2, '0'),
            year: mp.year,
            games: gamesInThatMonth
          }),
          amount: totalPaidForMonth,
          dateLabel: formatPaidTime(ts),
          timestamp: ts
        })
      }
    }

    // 10. Registos financeiros extras
    if (extraTxData) {
      for (const tx of extraTxData) {
        const isExpense = tx.kind === 'expense'
        const ts = new Date(tx.created_at).getTime()
        const dt = new Date(tx.created_at)

        initialLogs.push({
          key: `extra_${tx.id}`,
          extraId: tx.id,
          type: 'extra',
          year: dt.getFullYear(),
          month: dt.getMonth() + 1,
          isExpense,
          isExtra: true,
          isVirtual: false,
          icon: isExpense ? 'trending_down' : 'trending_up',
          playerName: tx.title,
          description: isExpense ? t('finances.balance.extraExpenseDesc') : t('finances.balance.extraIncomeDesc'),
          amount: Number(tx.amount) || 0,
          dateLabel: formatPaidTime(ts),
          timestamp: ts
        })
      }
    }

    paymentLogs.value = initialLogs.sort((a, b) => b.timestamp - a.timestamp)
  } catch (err) {
    console.error('Erro ao carregar finanças:', err)
  } finally {
    loading.value = false
  }
}

async function sendPushReminder() {
  $q.notify({ type: 'info', message: t('finances.notify.infoSearchingDebtors') })
       
  try {
    const devedoresMensalidade = pendentes.value.filter(m => !m.is_virtual).map(m => m.id)
    const devedoresJogos = []
    
    groupedDebts.value.forEach(match => {
      match.unpaid_players.forEach(p => {
        if (p.profile_id && !devedoresJogos.find(d => d.profile_id === p.profile_id)) {
          devedoresJogos.push({ profile_id: p.profile_id, location: match.location, date: match.date })
        }
      })
    })

    const todosDevedoresIds = [...new Set([...devedoresMensalidade, ...devedoresJogos.map(d => d.profile_id)])]
    
    if (todosDevedoresIds.length === 0) {
      $q.notify({ type: 'warning', message: t('finances.notify.warnNoDebtorsApp') })
      return
    }

    const { data: subs, error: subError } = await supabase.from('push_subscriptions').select('profile_id, subscription').in('profile_id', todosDevedoresIds)
    
    if (subError || !subs || subs.length === 0) {
      $q.notify({ type: 'warning', message: t('finances.notify.warnNoPushEnabled') })
      return
    }

    let sentCount = 0
    const mesFormatado = currentMonthLabel.value 

    for (const row of subs) {
      if (!row.subscription) continue
               
      let textoNotificacao = ''
               
      if (devedoresMensalidade.includes(row.profile_id)) {
        textoNotificacao = t('finances.notify.pushMsgMonthly', { month: mesFormatado })
      } else {
        const jogo = devedoresJogos.find(d => d.profile_id === row.profile_id)
        textoNotificacao = t('finances.notify.pushMsgMatch', { date: formatDate(jogo.date), location: jogo.location })
      }

      const { error: fnError } = await supabase.functions.invoke('send-push', {
        body: {
          subscription: row.subscription,
          title: t('finances.notify.pushTitleMatchDay'),
          message: textoNotificacao,
          url: `/club/${props.id}/finances`
        }
      })

      if (!fnError) {
        sentCount++
      } else {
        console.error("Erro ao enviar para o perfil:", row.profile_id, fnError)
      }
    }

    if (sentCount > 0) {
      $q.notify({ type: 'positive', icon: 'notifications_active', message: t('finances.notify.alertsSent', { count: sentCount }) })
    }

  } catch (error) {
    console.error('Erro ao enviar push:', error)
    $q.notify({ type: 'negative', message: t('finances.notify.errCriticalPush') })
  }
}

async function updateBillingMode(member, newMode) {
  const [year, month] = selectedMonthStr.value.split('-')
  const existingPayment = paymentsList.value.find(p => member.is_virtual ? p.virtual_player_id === member.id : p.profile_id === member.id)
  
  let err = null
  if (existingPayment) {
    const { error } = await supabase.from('club_monthly_payments').update({ billing_mode: newMode }).eq('id', existingPayment.id)
    err = error
  } else {
    const payload = { club_id: props.id, year: Number(year), month: Number(month), paid: false, billing_mode: newMode }
    if (member.is_virtual) payload.virtual_player_id = member.id; else payload.profile_id = member.id
    const { error } = await supabase.from('club_monthly_payments').insert([payload])
    err = error
  }

  if (err) {
    $q.notify({ type: 'negative', message: t('finances.notify.errSupabase') + err.message })
  } else {
    $q.notify({ type: 'info', message: t('finances.notify.configSavedMonth') })
    await fetchFinances()
  }
}

const paidTimestamps = ref({})

function formatPaidTime(ts) {
  return new Date(ts).toLocaleString(locale.value, {
    day: '2-digit',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit'
  })
}

onMounted(async () => {
  if (!authStore.user) {
    const { data: { user } } = await supabase.auth.getUser()
    if (user) { authStore.user = user; await authStore.fetchProfile(user.id) }
  }
  
  if (authStore.user && (!clubStore.currentClub || clubStore.currentClub.id !== props.id)) {
    const { data } = await supabase.from('club_members').select('*, clubs(*)').eq('club_id', props.id).eq('profile_id', authStore.user.id).single()
    if (data) clubStore.setClub(data.clubs)
  }

  const isTreasurer = clubStore.currentClub?.can_manage_finances || clubStore.currentClub?.is_owner
  if (!isTreasurer) {
    $q.notify({ type: 'negative', icon: 'security', message: t('finances.notify.errRestricted') })
    router.push(`/club/${props.id}`)
    return
  }

  await fetchFinances()
})
</script>

<style scoped>
.page-light-premium { background-color: #f0fdf4; min-height: 100vh; }
.club-header-block { background: linear-gradient(135deg, #2E7D32 0%, #0A2E0C 100%); border-radius: 16px; box-shadow: 0 10px 25px rgba(10, 46, 12, 0.2); }
.match-card-light { background-color: #ffffff; border-radius: 16px; border: 1px solid #bbf7d0; box-shadow: 0 4px 15px rgba(0, 0, 0, 0.03); }
.font-fut {
  font-family: 'Roboto', sans-serif;
  font-weight: 800;
}
.transition-hover { transition: all 0.2s ease; cursor: pointer; }
.transition-hover:hover { background-color: rgba(255, 255, 255, 0.5); transform: translateX(4px); }
</style>