# GO-MODE-EXPERT-ADVISOR-
On my way to make the best expert advisor for unprofitable //+------------------------------------------------------------------+
//| OMO*IAN PRO-BOT 1                                                |
//| Universal Multi-Asset Adaptive & SMC Expert Advisor (MT5)        |
//| Trades: Forex, Metals, Crypto, Indices, Energies, Stocks/CFDs    |
//| Automatically scales stops, buffers, slippage, volatility gates, |
//| tick-size rounding, and SMC thresholds to each symbol's price    |
//| magnitude and live volatility regime.                            |
//|                                                                  |
//| Features: Regime-Adaptive Trend/Breakout/Range + Fibonacci, BOS, |
//| Liquidation Sweep Awareness, Cumulative Delta (proxy), Order     |
//| Blocks, Rejection Blocks, FVGs, Auto-Mapped SMT Divergence, and  |
//| Multi-Stage Partial Closings + ATR Break-Even.                   |
//| Test thoroughly on demo before live use.                         |
//+------------------------------------------------------------------+
#property strict
#property version   "3.10"
#property description "OMO*IAN PRO-BOT 1: Universal M5 9/21 EMA + VWAP + 5/8 SMC + Multi-Pair SMT EA."

#include <Trade/Trade.mqh>
CTrade trade;

//--------------------------- Enums ----------------------------------
enum ENUM_ASSET_CLASS
{
   ASSET_AUTO      = 0,  // Auto-detect from symbol & specs
   ASSET_FOREX     = 1,  // Forex pairs
   ASSET_METAL     = 2,  // Metals (XAU, XAG, etc.)
   ASSET_CRYPTO    = 3,  // Crypto (BTC, ETH, SOL, etc.)
   ASSET_INDEX     = 4,  // Equity Indices (US30, NAS100, DAX, etc.)
   ASSET_ENERGY    = 5,  // Energies (WTI, BRENT, NGAS, etc.)
   ASSET_STOCK_CFD = 6   // Equities / Other CFDs
};

//--------------------------- Inputs ---------------------------------
input group "General — OMO*IAN PRO-BOT 1"
input string           InpTradeSymbol          = "";           // Empty = chart symbol
input ENUM_ASSET_CLASS InpAssetClass           = ASSET_AUTO;   // Asset class (auto-detected)
input ENUM_TIMEFRAMES  InpSignalTF             = PERIOD_M5;    // Signal timeframe (M5 analysis & execution)
input ulong            InpMagicNumber          = 26121201;
input bool             InpEnableTrading        = true;         // Live/automatic execution enabled
input bool             InpAllowLong            = true;
input bool             InpAllowShort           = true;
input bool             InpShowDashboard        = true;         // Show compact on-chart status

input group "Universal Magnitude & Volatility Adaptation"
input int              InpVolBaselineBars      = 100;          // Rolling bars for ATR% baseline
input bool             InpUseVolRatioFilter    = true;         // Gate extremes vs symbol's own baseline
input double           InpMinVolRatio          = 0.35;         // Min ATR / Baseline ATR
input double           InpMaxVolRatio          = 3.50;         // Max ATR / Baseline ATR
input double           InpMinATRPercent        = 0.0;          // Optional abs ATR% floor (0 = auto/off)
input double           InpMaxATRPercent        = 0.0;          // Optional abs ATR% cap   (0 = auto/off)
input bool             InpDynamicStopScaling   = true;         // Scale ATR stop multiplier by sqrt(volRatio)
input double           InpMinStopScale         = 0.80;         // Min stop-distance scale factor
input double           InpMaxStopScale         = 1.45;         // Max stop-distance scale factor
input double           InpMaxSlippageATR       = 0.05;         // Dynamic slippage as fraction of ATR
input int              InpMaxSlippageCapPts    = 250;          // Hard cap for dynamic slippage in points
input double           InpMaxSpreadATR         = 0.14;         // Universal scale-free spread/ATR limit
input int              InpMaxSpreadPoints      = 0;            // Optional raw points cap (0 = off)

input group "Risk Management"
input double           InpRiskPercent          = 5.0;          // Equity risk per trade (%)
input double           InpRewardRisk           = 2.0;          // Final TP R-multiple
input double           InpDailyLossLimitPct    = 15.0;         // Stop new trades after daily loss (%) [3 x 5% risk]
input int              InpMaxConsecutiveLosses = 3;
input int              InpCooldownBars         = 8;
input bool             InpCloseOnDailyLimit    = false;        // Close EA position at daily limit

input group "Partial Closings & ATR Break-Even"
input bool             InpEnablePartialClose   = true;
input double           InpTP1_R                = 1.0;          // Stage 1 partial close R-multiple
input double           InpTP1_ClosePct         = 50.0;         // % of initial volume closed at TP1
input bool             InpEnableTP2            = true;
input double           InpTP2_R                = 1.5;          // Stage 2 partial close R-multiple
input double           InpTP2_ClosePct         = 25.0;         // % of initial volume closed at TP2
input bool             InpMoveSLToBEAfterTP1   = true;         // Move SL to Break-Even after TP1
input double           InpBEBufferATR          = 0.05;         // Scale-free BE buffer (fraction of entry ATR)

input group "Trend Module"
input int              InpFastEMA              = 9;
input int              InpSlowEMA              = 21;
input int              InpPullbackEMA          = 9;

input group "VWAP Filter"
input bool             InpUseVWAP              = true;         // Enable session daily VWAP
input bool             InpRequireVWAPAlign     = true;         // Long >= VWAP, Short <= VWAP
input double           InpVWAPMaxExtATR        = 0.0;          // Max distance from VWAP in ATRs (0 = off)
input int              InpADXPeriod            = 14;
input double           InpTrendMinADX          = 22.0;
input int              InpRSIPeriod            = 14;
input double           InpTrendLongRSI         = 52.0;
input double           InpTrendShortRSI        = 48.0;

input group "Breakout Module"
input int              InpDonchianBars         = 20;
input double           InpBreakoutMinADX       = 20.0;
input double           InpBreakoutLongRSI      = 55.0;
input double           InpBreakoutShortRSI     = 45.0;
input double           InpMaxSignalBarATR      = 2.8;

input group "Range Module"
input int              InpBandsPeriod          = 20;
input double           InpBandsDeviation       = 2.0;
input double           InpRangeMaxADX          = 18.0;
input double           InpRangeLongRSI         = 32.0;
input double           InpRangeShortRSI        = 68.0;

input group "Base Stop Multipliers"
input int              InpATRPeriod            = 14;
input double           InpStopATRTrend         = 1.8;
input double           InpStopATRBreakout      = 1.8;
input double           InpStopATRRange         = 1.5;

input group "SMC Confluence Engine"
input bool             InpUseSMCFilter         = true;         // Require SMC confluence on module signals
input int              InpMinConfluenceScore   = 5;            // Minimum aligned SMC signals (5 of 8)
input bool             InpRequireBOS           = false;        // Hard gate: direction must match BOS
input bool             InpRequireSMT           = false;        // Hard gate: require active SMT divergence
input bool             InpAllowDirectSMCEntry  = false;        // Enter directly on high-confluence SMC setup
input int              InpDirectSMCMinScore    = 4;            // Min score for direct SMC entry
input bool             InpDrawSMCObjects       = true;         // Draw BOS, OB, FVG, RB & Fib on chart

input group "Structure (BOS) & Fibonacci"
input bool             InpUseBOS               = true;
input int              InpSwingStrength        = 2;            // Bars left/right for pivot high/low
input int              InpStructureLookback    = 120;
input bool             InpUseFibonacci         = true;
input double           InpFibMinLevel          = 0.50;         // Retracement zone start (e.g. 0.50 / 0.618)
input double           InpFibMaxLevel          = 0.786;        // Retracement zone end

input group "Liquidation / Stop-Hunt Sweep Awareness"
input bool             InpUseLiqSweep          = true;
input int              InpLiqLookbackBars      = 40;
input int              InpLiqValidBars         = 8;
input double           InpLiqVolMult           = 1.5;          // Tick volume spike vs SMA(20)
input bool             InpBlockChasingSweep    = true;         // Block entries immediately chasing a sweep

input group "Cumulative Delta (Tick-Volume Proxy)"
input bool             InpUseCumDelta          = true;
input int              InpDeltaWindow          = 20;
input double           InpDeltaMinAbsRatio     = 0.10;         // Normalized delta ratio (-1..1)
input bool             InpDeltaAllowDivergence = true;

input group "Order Blocks, Rejection Blocks & FVGs"
input bool             InpUseOrderBlock        = true;
input int              InpOBLookback           = 60;
input double           InpOBImpulseATR         = 1.5;          // Displacement move in ATRs
input bool             InpUseRejectionBlock    = true;
input int              InpRBLookback           = 20;
input double           InpRBWickBodyRatio      = 1.8;
input double           InpRBMinRangeATR        = 0.8;
input bool             InpUseFVG               = true;
input int              InpFVGLookback          = 50;
input double           InpFVGMinSizeATR        = 0.25;         // Min gap size in ATRs
input double           InpZoneTouchATR         = 0.35;         // Proximity tolerance around zone in ATRs

input group "SMT Divergence (Auto-Mapped)"
input bool             InpUseSMT               = true;
input string           InpSMTSymbol            = "";           // Optional extra/override pair; empty = watch all correlated pairs
input int              InpSMTLookbackBars      = 60;
input int              InpSMTMaxTimeDiffBars   = 3;

//--------------------------- Data Types -----------------------------
struct ZoneInfo
{
   bool     active;
   bool     bullish;
   double   top;
   double   bottom;
   datetime time;
   bool     mitigated;
};

struct PartialTrack
{
   ulong  ticket;
   double initialVol;
   double initialRisk;
   double entryATR;
   bool   tp1Done;
   bool   tp2Done;
   bool   beDone;
};

struct VolProfile
{
   double atr;
   double atrPct;
   double baselineATRPct;
   double volRatio;
   double stopScale;
   double spreadATR;
   int    slippagePts;
};

struct SMTPair
{
   string symbol;
   bool   inverse;
};
