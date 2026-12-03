<template>
	<view class="container" :style="miniNavPageStyle()">
		<view class="leader-nav" :style="miniNavBarStyle()">
			<text class="back" :style="miniNavTitleStyle()" @click="goBack">‹</text>
			<text class="title" :style="miniNavTitleStyle()">售后详情</text>
			<text class="nav-space"></text>
		</view>

		<view class="page" v-if="loading">
			<view class="empty">售后详情加载中</view>
		</view>

		<view class="page" v-else>
			<view class="status-panel">
				<text class="status-title">{{ statusTitle }}</text>
				<text v-if="isPending" class="status-desc">团员申请退款</text>
			</view>

			<view class="section">
				<view class="section-head">
					<text class="section-title">退款金额</text>
					<text class="amount">¥{{ refundAmount }}</text>
				</view>
				<text class="member">{{ order.nickname || order.trueName || '团员' }}申请退款</text>
				</view>

				<view class="section">
					<text class="section-title">退款明细</text>
					<view v-if="isPending && applyRecordItems.length" class="refund-apply-section">
						<text class="refund-record-title">申请中记录：</text>
						<view class="refund-type-row">
							<text v-for="item in applyRecordItems" :key="item.text" class="refund-type-item refund-type-item-apply" :class="{ 'refund-type-item-return': item.isReturn, 'refund-type-item-only': !item.isReturn }">{{ item.text }} {{ item.num }}{{ item.unit }}</text>
						</view>
					</view>
					<view v-if="refundTypeList(false).length" class="refund-record-section">
						<text class="refund-record-title">订单商品已退记录；</text>
						<view class="refund-record-table">
							<view v-for="(row, rowIndex) in refundTypeRows(false)" :key="rowIndex" class="refund-record-row">
								<text v-for="item in row" :key="item.text" class="refund-record-cell">{{ item.text }} {{ item.num }}{{ refundRecordUnit(item) }}</text>
							</view>
						</view>
					</view>
					<view v-for="goods in displayRefundGoods" :key="goods.id || (goods.name + '-' + (goods.specText || ''))" class="goods-row">
					<image :src="goods.img" class="goods-image" mode="aspectFill" />
					<view class="goods-content">
						<text class="goods-name">{{ goods.name }}</text>
						<text v-if="goods.specText" class="goods-spec">{{ goods.specText }}</text>
						<view class="goods-footer">
							<text class="goods-price">¥{{ goods.price }}</text>
							<text class="goods-num">{{ refundDetailLabel }}{{ displayRefundNumForGoods(goods) }}{{ goodsUnit(goods) }}</text>
						</view>
					</view>
				</view>
				<view v-if="displayRefundGoods.length === 0" class="empty">暂无退款商品</view>
			</view>

			<view class="section">
				<text class="section-title">申请原因</text>
				<text class="content">{{ order.reason || '未填写' }}</text>
				<text class="section-title sub-title">补充说明</text>
				<text class="content">{{ order.refundDesc || '未填写' }}</text>
				<view v-if="order.images.length" class="image-list">
					<image v-for="(image, index) in order.images" :key="index" :src="image" class="refund-image" mode="aspectFill" />
				</view>
				<view class="info-row"><text class="label">申请时间</text><text class="value">{{ applyTimeText }}</text></view>
			</view>

			<view class="section">
				<text class="section-title">售后历史</text>
			<view v-for="(item, index) in displayHistory" :key="index" class="history-row">
				<text class="history-content">{{ item.content || item.remark || item.reason || item.statusText || '售后处理记录' }}</text>
				<text class="history-time">{{ item.time || item.createTime || item.applyTime || '' }}</text>
			</view>
			<view v-if="displayHistory.length === 0" class="empty">暂无售后历史</view>
			</view>
		</view>

		<view v-if="isPending" class="bottom-bar">
			<view class="action secondary" @click="openRejectReason">不同意</view>
			<view class="action primary" @click="approveRefund">同意</view>
		</view>
		<RefundReason ref="RefundReasonRef" @childEvent="rejectRefund" />
	</view>
</template>

<script>
import RefundReason from "./refundReason.vue"
import { approveLeaderRefundOrder, getLeaderOrderInfo } from "@/api/leader.js"
import { getRefundRecords } from "@/api/group.js"
import { resolveMemberRefundFlag } from "@/utils/memberOrder.js"
import { mergeMemberOrderRefundRecords, normalizeMemberRefundRecord } from "@/utils/memberOrder.js"
import {
	REFUND_APPROVE_STATUS,
	attachLeaderRefundSegments,
	buildRefundApprovalPayload,
	buildLeaderRefundSelection,
	getLeaderGoodsApplyMap,
	getLeaderGoodsUnit,
	getLeaderRefundApplySummary,
	getLeaderRefundProcessedByGoods,
	isLeaderRefundApprovalEmpty,
	resolveLeaderRefundNum,
	isLeaderRefundableGoods,
	normalizeLeaderOrder,
	normalizeLeaderOrderGoods,
	parseLeaderRefundGoodsSegments
} from "@/utils/leaderOrder.js"
import { pickActionErrorMessage, showActionError } from "@/utils/feedback.js"

export default {
	components: { RefundReason },
	data() {
		return {
			orderNo: '',
			order: normalizeLeaderOrder({}),
			// 售后记录接口返回的完整商品行，用于补齐订单详情可能未下发的已退商品
			refundFullGoods: [],
			// 售后记录接口返回的申请记录，与售后列表共用同一份数据口径
			refundApplyRecords: [],
			loading: false
		}
	},
	computed: {
		isPending() {
			return this.order.refundStatusText === '待处理退货'
		},
		// 申请相关统计统一用售后记录接口的数据，与售后列表同源；接口失败时退回订单内嵌历史
		applyRecords() {
			const records = this.refundApplyRecords.length
				? this.refundApplyRecords
				: (Array.isArray(this.order.history) ? this.order.history : [])
			// 最新申请在前，保证申请原文、展示数量、审核体取同一条记录
			return records.slice().sort((a, b) => Number((b && b.addTime) || 0) - Number((a && a.addTime) || 0))
		},
		currentApplyRecord() {
			const history = this.applyRecords
			return history.find(item => item.statusKey === 'pending' && item.refundGoodsMsg) ||
				history.find(item => item.statusKey === 'pending') ||
				// 已退款/未同意等已处理状态：仍取最近一条带申请原文的记录，
				// 否则「退款明细」会因为没有 pending 记录而显示「暂无退款商品」
				history.find(item => item.refundGoodsMsg) ||
				null
		},
		currentRefundSegments() {
			return parseLeaderRefundGoodsSegments((this.currentApplyRecord && this.currentApplyRecord.refundGoodsMsg) || '')
		},
		// 累计退款明细（已处理状态用）：累计退款数量 = refundNum（退待收货部分）+ refundGoodsNum（退已收货部分）。
		// 这行必须和接口的 refundFee 口径一致：黑玉米 refundNum=1+refundGoodsNum=2 → 3 件 × 0.4 = 1.2，
		// 大洋芋 1+1=2 件 × 0.45 = 0.9，合计 2.1 = refundFee。
		cumulativeRefundGoods() {
			const goodsList = Array.isArray(this.order.goods) ? this.order.goods : []
			return goodsList
				.map(goods => {
					const num = Number(goods.refundNum || 0) + Number(goods.refundGoodsNum || 0)
					if (num <= 0) return null
					return Object.assign({}, goods, {
						currentRefundNum: num,
						currentRefundAmount: Number((Number(goods.price || 0) * num).toFixed(2))
					})
				})
				.filter(Boolean)
		},
		refundGoods() {
			// 已处理（已退款/未同意）：展示累计退款明细，与「退款金额 = refundFee」口径保持一致；
			// 待处理：展示本次申请明细（来自申请原文），团长才知道这次要退什么。
			if (!this.isPending) {
				// cumulativeRefundGoods 是 computed（取值即数组），不能当方法调用，
				// 否则渲染时抛 TypeError，setData 中断，页面会一直停在「售后详情加载中」。
				const cumulative = this.cumulativeRefundGoods
				if (cumulative.length) return cumulative
			}
			const goodsList = Array.isArray(this.order.goods) ? this.order.goods : []
			// 同名多规格行按顺序各自认领一条申请记录，避免共用同一条金额把总额算重
			const matched = attachLeaderRefundSegments(goodsList, this.currentRefundSegments)
			if (matched.length) return matched
			// 申请原文没匹配上时退回「可退款项」兜底，避免审核体 refundOrderGoodsMap 为空
			return goodsList.filter(isLeaderRefundableGoods)
		},
		// 是否存在已审核同意的退款记录；决定「已退 N份」是否应显示本次申请占坑数量
		hasApprovedRefundRecord() {
			const history = Array.isArray(this.order.history) ? this.order.history : []
			return history.some(item => item && (item.statusKey === 'approved' || Number(item.isAgree || 0) === 1))
		},
		// 与「订单商品已退记录」表格同源：按商品名 + 规格汇总已退数量
		processedRefundTotals() {
			const history = Array.isArray(this.order.history) ? this.order.history : []
			const items = getLeaderRefundProcessedByGoods(this.order, history, this.refundFullGoods)
			const totals = {}
			items.forEach(item => {
				const match = String(item.text || '').match(/^(.*) 已(?:退款|退货退款)$/)
				if (!match) return
				const key = match[1]
				if (!totals[key]) totals[key] = { label: key, num: 0 }
				totals[key].num += Number(item.num || 0)
			})
			return totals
		},
		// 退款明细展示行待处理状态只展示本订单已退过的商品：商品名 + 规格 + 已退数量 + 单位
		displayRefundGoods() {
			if (!this.isPending) {
				return this.refundGoods.map(goods => Object.assign({}, goods, {
					displayRefundNum: this.refundNumForGoods(goods)
				}))
			}
			const processed = this.processedRefundTotals
			const allGoods = Array.isArray(this.order.goods) ? this.order.goods : []
			return Object.keys(processed).map(label => {
				const item = processed[label]
				const parts = label.split(' ')
				const name = parts[0] || label
				const spec = parts.length > 1 ? parts.slice(1).join(' ') : ''
				const source = allGoods.find(goods => `${String(goods.name || '')}${goods.specText ? ' ' + goods.specText : ''}` === label) ||
					allGoods.find(goods => String(goods.name || '') === name && (!spec || String(goods.specText || '') === spec)) || {}
				return Object.assign({}, source, {
					name,
					specText: spec,
					unit: getLeaderGoodsUnit(source),
					price: source.price || 0,
					currentRefundNum: 0,
					currentRefundAmount: 0,
					displayRefundNum: item.num
				})
			})
		},
		// 申请中记录：与售后列表同口径，按商品行展示商品名 + 规格 + 申请类型 + 数量 + 单位
		applyRecordItems() {
			if (!this.isPending) return []
			const map = getLeaderGoodsApplyMap(this.order, this.applyRecords)
			const goodsList = Array.isArray(this.order.goods) ? this.order.goods : []
			return Object.keys(map).reduce((result, key) => {
				const goods = goodsList.find(item => String(item.id || item.goodsId || item.name) === String(key)) || {}
				;(map[key] || []).forEach(item => {
					const num = Number(item.num || 0)
					if (!(num > 0)) return
					result.push({ text: item.text, num, unit: getLeaderGoodsUnit(goods), isReturn: Boolean(item.isReturn) })
				})
				return result
			}, [])
		},
		// 订单详情接口不返回 refundFlag，审核时要回传：
		// ① 订单上已有（mergeMemberOrderRefundRecords 已解析）→ 直接用；
		// ② 本次申请记录带 → 用它；
		// ③ 记录没加载出来 → 按商品行推断（与 C 端同一套规则），避免审核体丢掉 refundFlag。
		effectiveRefundFlag() {
			const orderFlag = Number(this.order.refundFlag || 0)
			if (orderFlag) return orderFlag
			const record = this.currentApplyRecord
			const recordFlag = Number((record && record.refundFlag) || 0)
			if (recordFlag) return recordFlag
			return resolveMemberRefundFlag({}, this.order.goods || [])
		},
		// 退款明细右侧统一显示「已退 N份」
		refundDetailLabel() {
			return '已退'
		},
		refundAmount() {
			// 已处理（已退款/未同意）：接口的订单累计退款总额最权威，其次累加记录金额，最后按累计明细推算。
			// 待处理：显示「本次申请要退多少」，不能拿订单累计总额顶替。
			if (!this.isPending) {
				const orderFee = Number(this.order.refundFee || 0)
				if (orderFee > 0) return Number(orderFee.toFixed(2))
				const recordFee = (Array.isArray(this.order.history) ? this.order.history : [])
					.reduce((total, item) => total + Number(item.refundFee || 0), 0)
				if (recordFee > 0) return Number(recordFee.toFixed(2))
			}
			// 本次申请合计（或累计明细兜底）：明细与金额同源，保证两者对得上
			let total = 0
			this.refundGoods.forEach(goods => {
				const amount = goods.currentRefundAmount !== undefined
					? Number(goods.currentRefundAmount || 0)
					: Number((Number(goods.price || 0) * this.refundNumForGoods(goods)).toFixed(2))
				total += amount
			})
			return Number(total.toFixed(2))
		},
		statusTitle() {
			if (this.isPending) return '待团长处理'
			if (this.order.refundStatusText === '已退货') {
				return this.effectiveRefundFlag === 2 ? '已退货退款' : '已退款'
			}
			if (this.order.refundStatusText === '未同意') return '未同意'
			return this.order.refundStatusText || '售后详情'
		},
		applyTimeText() {
			const history = Array.isArray(this.order.history) ? this.order.history : []
			const applyRecord = history.find(item => item.statusKey === 'pending' || String(item.content || '').includes('申请退款'))
			return (applyRecord && (applyRecord.time || applyRecord.createTime || applyRecord.applyTime)) ||
				this.order.applyTime ||
				this.order.orderTime ||
				'---'
		},
		displayHistory() {
			if (Array.isArray(this.order.history) && this.order.history.length) return this.order.history
			if (!this.order.orderNo) return []
			return [{
				content: `${this.order.nickname || this.order.trueName || '团员'}申请退款`,
				time: this.order.applyTime || this.order.orderTime || '',
				reason: this.order.reason || ''
			}]
		}
	},
	onLoad(options = {}) {
		this.orderNo = options.orderNo || options.id || ''
		const channel = this.getOpenerEventChannel && this.getOpenerEventChannel()
		if (channel && channel.on) {
			channel.on('sendParams', data => {
				this.applyOrder(data)
				this.loadOrderDetail()
			})
		}
		if (this.orderNo) this.loadOrderDetail()
	},
	methods: {
		applyOrder(data = {}) {
			// 旧 order 作为接口没下发字段的兜底，归一化结果回灌的安全性由
			// normalizeLeaderOrder 保证（派生字段不会覆盖新数据推出的状态，见 utils/leaderOrder.js）。
			this.order = normalizeLeaderOrder(Object.assign({}, this.order, data))
			this.orderNo = this.order.orderNo || this.orderNo
		},
		async loadOrderDetail() {
			if (!this.orderNo || this.loading) return
			this.refundFullGoods = []
			this.refundApplyRecords = []
			this.loading = true
			try {
				const [detailResult, recordsResult] = await Promise.allSettled([
					getLeaderOrderInfo({ orderNo: this.orderNo }),
					getRefundRecords({ orderNo: this.orderNo })
				])
				if (detailResult.status === 'fulfilled') this.applyOrder(detailResult.value.data || {})
				// 售后列表用记录接口作为申请数量口径，详情必须优先采用同一份记录，
				// 否则订单详情自带的 refundRecords 可能是旧数据（列表 1 份、详情 2 份）。
				// 记录接口失败时才退回订单详情内嵌记录；其 goods 都留作底部统计的完整商品行。
				const inlineRecords = Array.isArray(this.order.refundRecords) ? this.order.refundRecords : []
				let apiRecords = []
				if (recordsResult.status === 'fulfilled') {
					const data = recordsResult.value.data || {}
					if (Array.isArray(data.goods)) {
						this.refundFullGoods = data.goods.map(item => normalizeLeaderOrderGoods(item))
					}
					apiRecords = this.getRefundHistoryRows(data).map(item => normalizeMemberRefundRecord(item))
				}
				if (inlineRecords.length) {
					// 订单详情内嵌记录里的申请原文是最新口径，与售后列表优先数据源保持一致
					this.refundApplyRecords = inlineRecords.map(item => normalizeMemberRefundRecord(item))
					this.order = mergeMemberOrderRefundRecords(this.order, inlineRecords)
				} else if (apiRecords.length) {
					this.refundApplyRecords = apiRecords
					this.order = mergeMemberOrderRefundRecords(this.order, apiRecords)
				}
			} catch (err) {
				console.log('加载团长售后详情失败：', err)
			} finally {
				this.loading = false
			}
		},
		getRefundHistoryRows(data) {
			if (Array.isArray(data)) return data
			if (!data || typeof data !== 'object') return []
			return ['records', 'refundRecords', 'recodes', 'history', 'logs']
				.reduce((result, key) => result.length ? result : (Array.isArray(data[key]) ? data[key] : []), [])
		},
		goBack() {
			uni.navigateBack({ delta: 1 })
		},
		buildSingleSelection() {
			// 与列表页/批量页共用同一套构造逻辑（申请原文优先，退回可退款项兜底）
			return buildLeaderRefundSelection(this.order, {
				refundFlag: this.effectiveRefundFlag,
				refundGoodsMsg: (this.currentApplyRecord && this.currentApplyRecord.refundGoodsMsg) || ''
			})
		},
		refundTypeList(pending) {
			if (pending) {
				// 本次申请：按申请原文统计，记录不可用时按订单申请类型与数量兜底
				return getLeaderRefundApplySummary(Object.assign({}, this.order, {
					refundFlag: this.order.refundFlag || this.effectiveRefundFlag
				}), this.applyRecords)
			}
			// 已处理统计：用完整商品行补齐、扣待审核申请量、带商品名+规格，与售后列表一致
			const history = Array.isArray(this.order.history) ? this.order.history : []
			return getLeaderRefundProcessedByGoods(this.order, history, this.refundFullGoods)
		},
		// 已退记录按每行两个数据切分，文字过长由表格单元格自动换行
		refundTypeRows(pending) {
			const list = this.refundTypeList(pending)
			const rows = []
			for (let i = 0; i < list.length; i += 2) rows.push(list.slice(i, i + 2))
			return rows
		},
		goodsUnit(row) {
			return getLeaderGoodsUnit(row)
		},
		// 与商品明细、申请中记录统一：数量单位取对应商品行的单位
		refundRecordUnit(item) {
			const label = String((item && item.text) || '').replace(/ 已(?:退款|退货退款)$/, '')
			const orderGoods = Array.isArray(this.order.goods) ? this.order.goods : []
			const goods = this.refundFullGoods.concat(orderGoods).find(row => {
				const rowLabel = `${String((row && row.name) || '')}${row && row.specText ? ' ' + row.specText : ''}`
				return rowLabel === label
			})
			return getLeaderGoodsUnit(goods)
		},
		refundNumForGoods(goods) {
			// 与审核体构造走同一个函数，保证「页面显示」=「实际提交」
			return resolveLeaderRefundNum(goods, this.effectiveRefundFlag)
		},
		displayRefundNumForGoods(goods) {
			// 展示行的数量只取已同意记录；没有已退记录则为 0，不把本次申请占坑算成已退
			if (goods && goods.displayRefundNum !== undefined) return Number(goods.displayRefundNum || 0)
			if (this.isPending && !this.hasApprovedRefundRecord) return 0
			return this.refundNumForGoods(goods)
		},
		approveRefund() {
			uni.showModal({
				title: '确认退款',
				content: '确认同意该售后退款吗？',
				success: res => {
					if (!res.confirm) return
					this.submitRefundApproval(REFUND_APPROVE_STATUS.AGREE, '')
				}
			})
		},
		openRejectReason() {
			this.$refs.RefundReasonRef.show({ orderNo: this.order.orderNo, selection: this.buildSingleSelection() })
		},
		rejectRefund(data) {
			this.submitRefundApproval(REFUND_APPROVE_STATUS.REJECT, data.val)
		},
		async submitRefundApproval(status, reason) {
			const selection = this.buildSingleSelection()
			const payload = buildRefundApprovalPayload({ selection, status, reason })
			// 兜底：内层 refundGoodsMap 为空同样是非法参数（orderGoodsId/refundNum/refundAmount 必填）
			if (isLeaderRefundApprovalEmpty(payload)) {
				uni.showToast({ title: '未匹配到退款商品，请重试', icon: 'none' })
				return
			}
			try {
				// silentToast：退款失败原文由本页 modal 展示（金额相关，必须让团长看清）
				await approveLeaderRefundOrder(payload, { silentToast: true })
				uni.showToast({ title: status === REFUND_APPROVE_STATUS.AGREE ? '退款成功' : '已拒绝', icon: 'success' })
				this.goBack()
			} catch (err) {
				showActionError(pickActionErrorMessage(err, '处理失败'), { title: '处理失败' })
			}
		}
	}
}
</script>

<style lang="scss" scoped>
.container { min-height: 100vh; padding-bottom: 132rpx; background: #f5f5f5; color: #222; box-sizing: border-box; }
.leader-nav { position: fixed; left: 0; right: 0; top: 0; z-index: 20; padding: 0 28rpx; display: grid; grid-template-columns: 160rpx minmax(0, 1fr) 160rpx; align-items: start; background: #fff; box-sizing: border-box; }
.back, .nav-space { width: 160rpx; }
.back { position: absolute; left: 28rpx; display: flex; align-items: center; color: #666; font-size: 48rpx; }
.title { position: absolute; left: 160rpx; right: 160rpx; font-size: 34rpx; font-weight: 500; text-align: center; }
.page { padding: 20rpx 24rpx; }
.status-panel { margin: -20rpx -24rpx 20rpx; padding: 36rpx 32rpx; color: #fff; background: #16a34a; }
.status-title { display: block; font-size: 36rpx; font-weight: 600; line-height: 50rpx; }
.status-desc { display: block; margin-top: 8rpx; font-size: 25rpx; line-height: 36rpx; opacity: 0.9; }
.section { margin-bottom: 18rpx; padding: 24rpx; background: #fff; border-radius: 8rpx; }
.section-head, .goods-footer, .info-row, .bottom-bar { display: flex; align-items: center; }
.section-head, .info-row { justify-content: space-between; }
.section-title { display: block; color: #222; font-size: 28rpx; font-weight: 600; line-height: 42rpx; }
.sub-title { margin-top: 24rpx; }
.amount { color: #f05b40; font-size: 32rpx; font-weight: 600; }
.member, .content { display: block; margin-top: 14rpx; color: #555; font-size: 25rpx; line-height: 38rpx; word-break: break-all; }
.refund-type-row { display: flex; flex-wrap: wrap; gap: 12rpx; margin-top: 12rpx; }
.refund-type-item { padding: 6rpx 14rpx; border-radius: 20rpx; background: #f1f8f2; color: #16a34a; font-size: 23rpx; }
.refund-type-item-apply { color: #ff8a8a; }
.refund-type-item-apply.refund-type-item-return { color: #ff2d1f; background: #f1f8f2; }
.refund-type-item-apply.refund-type-item-only { color: #ff8a8a; background: #fff9e6; }
.refund-record-section { margin-top: 12rpx; }
.refund-record-title { display: block; margin-bottom: 8rpx; color: #666; font-size: 23rpx; }
.refund-record-table { width: 100%; border: 1rpx solid #e5e5e5; border-radius: 8rpx; overflow: hidden; background: #fafafa; }
.refund-record-row { display: flex; }
.refund-record-cell {
	flex: 1;
	min-width: 0;
	padding: 10rpx 12rpx;
	border-right: 1rpx solid #e5e5e5;
	border-bottom: 1rpx solid #e5e5e5;
	color: #16a34a;
	font-size: 22rpx;
	text-align: center;
	line-height: 32rpx;
	white-space: normal;
	word-break: break-all;
}
.refund-record-cell:last-child { border-right: 0; }
.refund-record-row:last-child .refund-record-cell { border-bottom: 0; }
.goods-row { display: flex; padding: 20rpx 0; border-bottom: 1rpx solid #f0f0f0; }
.goods-row:last-of-type { border-bottom: 0; }
.goods-image { width: 120rpx; height: 120rpx; margin-right: 18rpx; background: #f2f2f2; border-radius: 6rpx; flex-shrink: 0; }
.goods-content { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.goods-name { font-size: 27rpx; line-height: 38rpx; }
.goods-spec { margin-top: 6rpx; color: #999; font-size: 23rpx; line-height: 32rpx; }
.goods-footer { justify-content: space-between; margin-top: auto; padding-top: 12rpx; }
.goods-price { color: #f05b40; font-size: 27rpx; }
.goods-num { color: #777; font-size: 24rpx; }
.image-list { display: flex; flex-wrap: wrap; gap: 14rpx; margin-top: 20rpx; }
.refund-image { width: 196rpx; height: 196rpx; background: #f2f2f2; border-radius: 6rpx; }
.info-row { min-height: 48rpx; margin-top: 24rpx; padding-top: 20rpx; border-top: 1rpx solid #f0f0f0; font-size: 25rpx; }
.label, .history-time { color: #888; }
.value { max-width: 470rpx; color: #333; text-align: right; word-break: break-all; }
.history-row { padding: 20rpx 0; border-bottom: 1rpx solid #f0f0f0; }
.history-row:last-of-type { border-bottom: 0; }
.history-content, .history-time { display: block; font-size: 25rpx; line-height: 38rpx; word-break: break-all; }
.history-time { margin-top: 6rpx; font-size: 23rpx; }
.empty { padding: 30rpx 0 10rpx; color: #999; font-size: 25rpx; text-align: center; }
.bottom-bar { position: fixed; left: 0; right: 0; bottom: 0; z-index: 10; min-height: 112rpx; gap: 14rpx; padding: 18rpx 24rpx; background: #fff; box-shadow: 0 -2rpx 14rpx rgba(0, 0, 0, 0.08); box-sizing: border-box; }
.action { flex: 1; min-width: 0; padding: 19rpx 10rpx; border-radius: 6rpx; font-size: 25rpx; text-align: center; white-space: nowrap; }
.secondary { color: #555; background: #f1f1f1; }
.primary { color: #fff; background: #16a34a; }
</style>
