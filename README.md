# TME310
Stress Strain
%% Read in the data
dataTable = readtable('July1_Bathyagonus3_test1.csv');
head(dataTable)

Quickly Visualize the data
It's important to know what your data look like. Always take some time to visualize your data, even with just simple plots so you can make sure nothing weird is going on.
figTime = figure('Name', 'Force–Time Curve');
plot(dataTable.Time, dataTable.Load, 'LineWidth', 1.5)
xlabel('Time (s)')
ylabel('Load (N)')
title('Force–Time Curve')
grid on

figDisp = figure('Name', 'Force–Displacement Curve');
plot(dataTable.Extension, dataTable.Load, 'LineWidth', 1.5)
xlabel('Extension (mm)')
ylabel('Load (N)')
title('Force–Displacement Curve')
grid on

Find and Annotate Key Values
There are some automatic ways to find key values in Matlab. Max, Min, Mean, etc are easy ones. 
% Specify the figure you want to use
figure(figDisp)

% Find the maximum load and its corresponding extension
[maxLoad, idxMax] = max(dataTable.Load);
extAtMax = dataTable.Extension(idxMax);

hold on
plot(extAtMax, maxLoad, 'ro', 'MarkerFaceColor', 'r')
text(extAtMax, maxLoad, sprintf('  Max Load = %.2f N', maxLoad), 'FontSize', 10)


Stiffness using Linear Region
We could try to calculate the stiffness of this material, but more work needs to be done to make sure we are getting a reliable answer.
linearRegion = dataTable.Extension < 5; % adjust threshold for your data
p = polyfit(dataTable.Extension(linearRegion), dataTable.Load(linearRegion), 1);
stiffness = p(1);

% Specify the figure you want to use
figure(figDisp)

% Plot fitted line on top of data
fitX = linspace(min(dataTable.Extension(linearRegion)), max(dataTable.Extension(linearRegion)), 100);
fitY = polyval(p, fitX);
plot(fitX, fitY, '--k', 'LineWidth', 2)
legend('Data', 'Max Load', sprintf('Linear Fit (%.2f N/mm)', stiffness), 'Location', 'best')


Interactive Point Selection
With biological data, sometimes we can't process things automatically. In that case, we have the user visually select the points of interest. Sometimes this is needed for yeild and crack values.
% Specify the figure you want to use
figure(figDisp)

% Let the user select points on the curve (e.g., yield point, fracture)
disp('Click on the plot to select points of interest. Press ENTER when done.')
[xSel, ySel] = ginput;   % User clicks points

% Plot selected points
plot(xSel, ySel, 'gs', 'MarkerFaceColor', 'g')

% Save selected points to new variables
selectedPoints = table(xSel, ySel, 'VariableNames', {'Extension', 'Load'});

% Display and save results
disp('Selected Points:')
disp(selectedPoints)

% Optionally save to file
writetable(selectedPoints, 'SelectedPoints.csv')
disp('Saved selected points to SelectedPoints.csv')


What we Learned
fprintf('Max load: %.2f N at %.2f mm\n', maxLoad, extAtMax);
fprintf('Approx. stiffness: %.2f N/mm\n', stiffness);
fprintf('%d points selected interactively.\n', height(selectedPoints));
