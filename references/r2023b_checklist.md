# R2023b Simulink Aesthetics Reference & Checklist

## 1. Standard Low-Saturation Color Palette (RGB `[0..1]`)

| Element | RGB Value | Hex | Usage |
| :--- | :--- | :--- | :--- |
| Scenario Area | `[0.93, 0.95, 0.97]` | `#EDF2F7` | Operating profiles / drive cycles |
| Control Area | `[0.91, 0.95, 0.99]` | `#E8F2FC` | Supervisory & closed-loop controllers |
| Plant Area | `[0.92, 0.96, 0.93]` | `#EAF5ED` | Mechanical & electrical physical models |
| Visualization Area | `[0.99, 0.96, 0.90]` | `#FCF4E5` | Logging buses & Chinese Scopes |
| Controller Subsystem | `[0.86, 0.93, 0.99]` | `#DBEAFE` | Active controller blocks / Scopes |
| Plant Subsystem | `[0.90, 0.96, 0.91]` | `#E6F5E8` | Engine, motor, battery, bus blocks |
| Feedback Return | `[0.92, 0.94, 0.97]` | `#EBF0F7` | Bottom mirrored measurement return |

## 2. Geometry & Spacing Defaults

- **Grid alignment**: Round all block coordinates to integers; align sequential chains on shared vertical centers (`y_center`).
- **Leaf subsystem spacing**: Column gap `70–100 px`, row gap `55–75 px`, bottom feedback track offset `~110 px` below lowest forward block.
- **Subsystem box minimum width**: `left_max_label_px + right_max_label_px + 90 px` reserve (e.g., `>= 400 px` for dense supervisory blocks like RCU).
- **Sum blocks**: Prefer `IconShape = 'rectangular'` with explicit sign lists (`+-`, `++-`) for clean orthogonal alignment.
- **Lookup tables**: Always use modern `1-D / 2-D Lookup Table` with `ExtrapMethod = 'Clip'` (never legacy pre-v7 blocks), parameterized via workspace structs.

## 3. R2023b Programmatic Snippets

### Detect CJK Font Safely on Windows
```matlab
function font = pick_cn_font()
    available = listfonts;
    candidates = {'Microsoft YaHei UI','Microsoft YaHei','微软雅黑','SimHei','黑体','SimSun'};
    font = 'Helvetica';
    for k = 1:numel(candidates)
        if any(strcmpi(candidates{k}, available))
            font = candidates{k};
            return;
        end
    end
end
```

### Create a R2023b Variant Subsystem Correctly
```matlab
% Do NOT create built-in/SubSystem and set_param(...,'Variant','on') (read-only in R2023b)
add_block('simulink/Ports & Subsystems/Variant Subsystem', blkPath);
% Clear default children, add In1/Out1, then add child SubSystems and set:
set_param(childPath, 'VariantControl', sprintf('CTRL_MODE == %d', idx));
```

### Configure a 3-Panel Chinese Scope (Clean Per-Trace Legends)
```matlab
cfg = get_param(scopePath, 'ScopeConfiguration');
cfg.NumInputPorts = '3';
cfg.LayoutDimensions = [3 1];
cfg.OpenAtSimulationStart = false;
cfg.DataLogging = false;
for k = 3:-1:1
    cfg.ActiveDisplay = num2str(k);
    cfg.Title = titles{k};
    cfg.YLabel = units{k};
    cfg.ShowLegend = true;
    cfg.ShowGrid = true;
end
% Name each line entering Mux individually; keep Mux->Scope line name ''
```

### Clickable Top-Level Scenario Button (`ClickFcn`)
```matlab
ann = Simulink.Annotation([mdl '/点击切换 | C1 城市方波']);
ann.Position = [x, y, x+320, y+44];
ann.BackgroundColor = '[0.91, 0.95, 0.99]';
ann.FontName = pick_cn_font();
ann.FontSize = 11;
ann.ClickFcn = "init_params('M4','C1'); disp('已切换至 C1 工况，点击运行即可');";
```

### Native Predictive Subsystems (`For Each` & `For Iterator` in R2023b)
```matlab
% 1) For Each Subsystem: ALWAYS add Inport/Outport BEFORE configuring ForEach block
add_block('simulink/Ports & Subsystems/For Each Subsystem', bankPath);
% ... add In1..InN and Out1..OutM first, then:
set_param([bankPath '/For Each'], ...
    'InputPartition',  {'on','off','off'}, ...
    'OutputConcatenation', {'on'});

% 2) For Iterator Subsystem: reset internal horizon states on every outer tick
set_param([loopPath '/For Iterator'], ...
    'IterationLimit', '12', ...
    'ResetStates', 'reset');
```

### High-Precision Batch Verification (Accelerator Mode)
```matlab
% Match MATLAB reference to < 1e-4 across all channels (including 2-D LUTs)
out = sim(mdl, 'Solver','ode23tb', 'RelTol','1e-9', 'AbsTol','1e-10', ...
          'SimulationMode','accelerator', 'ReturnWorkspaceOutputs','on');
```

### Programmatic `%#codegen` MATLAB Function Block (`Stateflow.EMChart`)
```matlab
add_block('simulink/User-Defined Functions/MATLAB Function', fnPath, 'Position', pos);
chart = find(sfroot, '-isa', 'Stateflow.EMChart', 'Path', fnPath);
chart.Script = fileread(codeFile);
% Bind lookup tables & calibration vectors as non-tunable Parameters
for i = 1:numel(paramNames)
    d = chart.find('-isa', 'Stateflow.Data', 'Name', paramNames{i});
    if isempty(d), d = Stateflow.Data(chart); d.Name = paramNames{i}; end
    d.Scope = 'Parameter'; d.Tunable = false;
end
% Explicitly set scalar output dimensions to avoid Unit-Delay feedback inference failures
outs = chart.find('-isa', 'Stateflow.Data', 'Scope', 'Output');
for i = 1:numel(outs), outs(i).Props.Array.Size = '1'; end
```
